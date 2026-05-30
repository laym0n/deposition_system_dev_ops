# Deposition System - Deployment (dev_ops)

This repository contains **deployment artifacts** (Docker Compose, configuration, and operational files) of a deposition system for scientific materials that combines mechanisms for long-term storage of digital objects, standardized metadata description based on **PREMIS**, and cryptographically verifiable attribution/authorship fixation using **distributed ledger (DLT) technologies**.

In other words, this repo is focused on **how to run the system** (infrastructure + integration points), not on implementing business logic.

---

## Technology stack

The deployment uses the following major components:

- **Docker / Docker Compose** - orchestration of all services.
- **Nginx** - single entry point (reverse proxy) for:
  - UI (`/`)
  - Core API (`/api/`)
  - Keycloak (`/keycloak/`)
  - Besu JSON-RPC (`/rpc/`, `/rpc-ws/`)
  - Grafana (`/grafana/`)
- **Core application** - Spring Boot application (container image: `ghcr.io/laym0n/deposition_system_core/application`).
- **UI** - web frontend (container image: `ghcr.io/laym0n/deposition_system_ui/deposition-system-ui`).
- **PostgreSQL** - primary relational database.
- **OpenSearch** - search/indexing for descriptive metadata and objects.
- **Keycloak** - identity and access management (OIDC provider).
- **RustFS** - S3-compatible object storage (configured as a small distributed cluster).
- **Hyperledger Besu** - Ethereum-compatible client running a **QBFT** private network (validators + RPC node).
- **Web3Signer** - transaction signer used by the application to interact with the Ethereum network.
- **Prometheus + Grafana** - monitoring and dashboards.

---

## Prerequisites

- Windows / Linux / macOS host with:
  - **Docker Engine** and **Docker Compose** (Compose v2 plugin recommended)
  - `openssl` (for TLS cert generation)
- At least **8 GB RAM** recommended (OpenSearch and the rest of the stack).

---

## Configuration overview

The stack is started by `docker-compose.yml` in the repo root.

Important local paths mounted into containers:

- `./docker/nginx/nginx.conf` - nginx routing.
- `./docker/nginx/certs/` - TLS certs used by nginx.
- `./besu/config/` - Besu genesis + static nodes + QBFT keys (generated output is expected under `besu/config/qbft-output/`).
- `./web3signer/keys/` - Web3Signer keystore + password file.
- `./data/` - persistent volumes for Postgres, OpenSearch, Keycloak, Prometheus, Grafana, RustFS, Besu.

The deployment uses **two different environment files**:

- **Compose interpolation file**: `.env` (used by Docker Compose for `${VAR}` substitutions in `docker-compose.yml`).
  - Template: `.compose.env.example` (copy to `.env`)
- **Application config** (Spring Boot properties): `application.env`
  - Template: `application.env.example` (copy to `application.env`)

---

## Deployment (from scratch)

Below are commands to bootstrap the environment assuming the following are **NOT generated yet**:

- `besu/config/qbft-output` (validator keys and generated genesis)
- `web3signer/keys` contents
- `docker/nginx/certs` TLS certificates

### 0) Choose your environment host name

This deployment is **environment-dependent**. Pick a host that users will access from their browsers.

- Linux/macOS example:
  ```bash
  export DEPLOY_HOST="deposition.local"
  ```
- Windows PowerShell example:
  ```powershell
  $env:DEPLOY_HOST = "deposition.local"
  ```

You will use this value when generating TLS certificates and when updating `.env` / UI OIDC authority.

Create the Compose env file:

```bash
cp .compose.env.example .env
```

Create the application env file:

```bash
cp application.env.example application.env
```

---

### 1) Generate TLS certificates for nginx

Nginx expects certificate files under `docker/nginx/certs/`.

#### Option A - Self-signed certificate (recommended for dev/test)

1) Create an OpenSSL config with SAN (DNS and/or IP).

> **Note (shell variables):** the example below uses `${DEPLOY_HOST}` expansion.
> If your shell does not expand variables inside a heredoc (or you are on Windows),
> just replace `${DEPLOY_HOST}` with your actual host name.

```bash
cat > openssl-local.cnf <<'EOF'
[req]
default_bits = 2048
prompt = no
default_md = sha256
x509_extensions = v3_req
distinguished_name = dn

[dn]
CN = ${DEPLOY_HOST}

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = ${DEPLOY_HOST}
EOF
```

2) Generate cert and key:

```bash
mkdir -p docker/nginx/certs
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout docker/nginx/certs/keycloak.key \
  -out docker/nginx/certs/keycloak.crt \
  -config openssl-local.cnf

# (Optional) also create fullchain/privkey names if you prefer those in nginx.conf
cp docker/nginx/certs/keycloak.crt docker/nginx/certs/fullchain.pem
cp docker/nginx/certs/keycloak.key docker/nginx/certs/privkey.pem
```

> Note: `docker/nginx/nginx.conf` currently uses `keycloak.crt` / `keycloak.key` for HTTPS.

#### Option B - Use a real certificate

Place your certificate and key into:

- `docker/nginx/certs/keycloak.crt`
- `docker/nginx/certs/keycloak.key`

---

### 2) Generate Besu QBFT network artifacts (validator keys + genesis)

This Compose setup expects the generated QBFT output under:

`besu/config/qbft-output/keys/<validatorAddress>/key.priv`

and uses `besu/config/genesis.json` and `besu/config/static-nodes.json`.

If you are starting from a clean state, generate the QBFT config using the Besu image.

> **Windows note:** `"${PWD}"` works in many Unix shells. On Windows PowerShell you can use
> `${PWD}` (object) or `$pwd.Path`. Example:
> `docker run --rm -v "${pwd.Path}/besu/config:/config" ...`

```bash
rm -rf besu/config/qbft-output
mkdir -p besu/config/qbft-output

docker run --rm -v "${PWD}/besu/config:/config" hyperledger/besu:latest \
  operator generate-blockchain-config \
  --config-file=/config/qbft-config.json \
  --to=/config/qbft-output \
  --private-key-file-name=key
```

Then copy the generated artifacts into the locations used by Compose:

```bash
cp -f besu/config/qbft-output/genesis.json besu/config/genesis.json

# If you want to regenerate static-nodes.json, you must also update docker-compose.yml
# with the new validator addresses (volume mounts).
```

Update the validator key mounts in `docker-compose.yml`:

- Replace `VALIDATOR1_ADDRESS`, `VALIDATOR2_ADDRESS`, `VALIDATOR3_ADDRESS`, `VALIDATOR4_ADDRESS`
  with the addresses generated by the Besu operator command.

Update the static nodes list:

- Copy `besu/config/static-nodes.json.example` to `besu/config/static-nodes.json`
  and replace `<ENODE_*>` placeholders with actual enodes from the generated output.

---

### 3) Generate Web3Signer keys (application signing account)

The application calls Ethereum through Web3Signer (`integration.ethereum.rpc-url=http://web3signer:9000`).

Web3Signer is configured with:

- `--keystores-path=/keys`
- `--keystores-password-file=/keys/password.txt`

Create the key material:

```bash
mkdir -p web3signer/keys

# Password for the keystore file
echo "changeit" > web3signer/keys/password.txt

# Generate an Ethereum private key
openssl rand -hex 32 > web3signer/keys/raw-private-key.txt

# Convert to a Web3 keystore JSON (using a temporary Node.js container).
# This keeps the host clean (no global installs).
docker run --rm -v "${PWD}/web3signer/keys:/keys" node:20-alpine sh -lc "\
  npm -s i -g ethereumjs-wallet@1.0.2 >/dev/null 2>&1 && \
  node -e 'const fs=require(\"fs\"); const Wallet=require(\"ethereumjs-wallet\").default; \
    const pk=Buffer.from(fs.readFileSync(\"/keys/raw-private-key.txt\",\"utf8\").trim(),\"hex\"); \
    const w=Wallet.fromPrivateKey(pk); \
    const json=w.toV3(fs.readFileSync(\"/keys/password.txt\",\"utf8\").trim()); \
    fs.writeFileSync(\"/keys/account-key.json\", JSON.stringify(json)); \
    console.log(\"0x\"+w.getAddress().toString(\"hex\"));'\
"
```

Update `application.env` to use the generated address:

```properties
integration.ethereum.from-address=0x<printed-address>
```

---

### 4) Update environment-dependent URLs

Update the following values:

#### `.env` (Compose interpolation)

- `DEPLOY_HOST=<your-host>`
- secrets/passwords (Postgres, Keycloak, OpenSearch, RustFS)

#### `application.env` (Spring Boot properties)

- `spring.security.oauth2.resourceserver.jwt.issuer-uri=https://<DEPLOY_HOST>/keycloak/realms/deposition`
- `oscm.integration.s3.presign-endpoint=...` (if you expose S3 outside)

#### `docker-compose.yml` (UI environment)

- `OIDC_AUTHORITY=https://<DEPLOY_HOST>/keycloak/realms/deposition`
- `ETHEREUM_RPC_URL=https://<DEPLOY_HOST>/rpc`

---

### 5) Start the stack

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

Follow logs (example):

```bash
docker compose logs -f nginx application
```

---

## Endpoints (via nginx)

Assuming you expose ports 80/443 to the host:

- UI: `https://<DEPLOY_HOST>/`
- API: `https://<DEPLOY_HOST>/api/`
- Keycloak: `https://<DEPLOY_HOST>/keycloak/`
- Besu JSON-RPC: `https://<DEPLOY_HOST>/rpc/`
- Besu WebSocket: `wss://<DEPLOY_HOST>/rpc-ws/`
- Grafana: `https://<DEPLOY_HOST>/grafana/`

---

## Notes and operational hints

- **Keycloak realm/bootstrap**: this Compose file runs Keycloak in `start-dev` mode. You will still need to create/import the `deposition` realm, clients, and users.
- **Besu QBFT regeneration**: if you regenerate validator keys, you must update both:
  - `besu/config/static-nodes.json`
  - validator key volume mounts in `docker-compose.yml`
- **Application truststore**: the `application` service mounts `./truststore.jks` into `/app/truststore.jks`.
  If you use self-signed certs for HTTPS, create/import your nginx certificate into this truststore or switch internal calls to HTTP where applicable.

---

## Quick start (when the repo already contains generated artifacts)

If `docker/nginx/certs/`, `web3signer/keys/`, and `besu/config/qbft-output/` are already present and correct:

```bash
docker compose up -d
```
