# SIPS Connect Platform Easy Deployment Guide.

This guide provides a straightforward approach to deploying the SIPS Connect Platform using Docker and Docker Compose. It is designed for users who may not be familiar with Docker or containerization.


## Prerequisites

1. **Docker**: Ensure Docker is installed on your system. You can download it from [Docker's official website](https://www.docker.com/get-started).
2. **Docker Compose**: This is typically included with Docker Desktop installations. If you're using Linux, you may need to install it separately. Follow the instructions on [Docker Compose's official documentation](https://docs.docker.com/compose/install/).
3. **Git**: Ensure Git is installed to clone the repository. You can download it from [Git's official website](https://git-scm.com/downloads).
4. **OpenSSL**: Required for generating self-signed certificates for HTTPS. Most Linux and macOS systems have it pre-installed. On Windows, you can get it from [OpenSSL for Windows](https://slproweb.com/products/Win32OpenSSL.html).
5. **Environment Variables**: You will need to set up environment variables for your deployment. Copy it from our `.env.example` file in the root directory of the project, and name it `.env`.
6. **PKI Certificate from SPS**: You must request a PKI certificate from SPS, as it is always required to sign transactions. The self-signed certificate instructions below are for application deployment.

## Important Environment Variables

| Variable                        | Description                                                      |
|---------------------------------|------------------------------------------------------------------|
| DB_PASSWORD                     | Database password used by Postgres, Keycloak, and SIPS Connect   |
| KEYCLOAK_KEYSTORE_PASSWORD      | Password for Keycloak's PKCS#12 SSL certificate (keycloak.p12)    |
| SIPS_CONNECT_TLS_PFX_PASSWORD   | Password for SIPS Connect's PKCS#12 SSL certificate (sips-connect.pfx) |

**Keep these passwords secure and do not share them publicly.**

## Application Ports

You can configure the application ports by changing the corresponding variables in your `.env` file. This allows you to avoid conflicts or fit your environment.

| Service         | Variable Name           | Default Host:Container | Description                |
|-----------------|------------------------|------------------------|----------------------------|
| SIPS Connect    | SIPS_CONNECT_PORT, SIPS_CONNECT_HTTPS_PORT | 9080:8080, 9443:443 | Main API service (HTTP/HTTPS) |
| Keycloak (IDP)  | IDP_PORT               | 8443:8443              | Identity provider (OIDC, HTTPS) |
| Grafana         | GRAFANA_PORT           | 9083:3000              | Monitoring dashboard       |
| Loki            | LOKI_PORT              | 3500:3100              | Log aggregation            |
| CoreBank Simulator | CB_PORT             | 9040:8080              | Local CoreBank API simulator |

Change these variables in your `.env` file to suit your needs.

## Backend Callback Mode

SIPS Connect calls the bundled CoreBank Simulator over the Compose network at `sips-corebank:8080`. The `ISO20022` endpoint URLs in `appsettings.json` target the simulator routes (`/api/CB/Verify`, `/Transfer`, `/Return`, `/Status`, and `/CompletionNotification`). Compose supplies matching test API credentials to both services. Use the simulator for development and integration testing only.

For P2G UAT, set these values in `.env`:

```env
ISO20022_VERIFICATION_URL=https://10.128.200.244:8991/api/v1/sips-connect/verify
ISO20022_TRANSFER_URL=https://10.128.200.244:8991/api/v1/sips-connect/payments/confirm
ISO20022_RETURN_URL=https://10.128.200.244:8991/api/v1/sips-connect/payments/reverse
ISO20022_STATUS_URL=https://10.128.200.244:8991/api/v1/sips-connect/payments/status
ISO20022_COMPLETION_NOTIFICATION_URL=https://10.128.200.244:8991/api/v1/sips-connect/payments/confirm

CALLBACK_AUTH_ENABLED=true
CALLBACK_TOKEN_ENDPOINT=https://<keycloak-host>/realms/<realm>/protocol/openid-connect/token
CALLBACK_CLIENT_ID=sips-connect-p2g
CALLBACK_CLIENT_SECRET=<secret>
CALLBACK_AUDIENCE=sps-p2g-gateway
```

The deployment also accepts `P2G_KEYCLOAK_TOKEN_URL`, `P2G_KEYCLOAK_CLIENT_ID`, and `P2G_KEYCLOAK_CLIENT_SECRET` as aliases for the callback token endpoint and client credentials.

The P2G token must include audience `sps-p2g-gateway` and the `p2g-sips-connect` role.
## Generating Self-Signed Certificates for HTTPS

To enable HTTPS for Keycloak and the Next.js portal, generate a self-signed certificate and key as follows (replace the IP with your own):

```sh
# Remember to update the host ip address in san.cnf
# 1. Generate a private key and self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout certs/tls.key -out certs/tls.crt -config san.cnf -extensions req_ext
# 2. Convert the key and certificate to a PKCS#12 file (for Keycloak, set your own password)
openssl pkcs12 -export -in certs/tls.crt -inkey certs/tls.key -out certs/keycloak.p12 -name keycloak -password pass:YOUR_PASSWORD
# 3. Convert the key and certificate to a PFX file (for SIPS Connect, set your own password)
openssl pkcs12 -export -in certs/tls.crt -inkey certs/tls.key -out certs/sips-connect.pfx -name sips-connect -password pass:YOUR_PASSWORD
# 4. Build the CA bundle file before starting Docker (prevents Docker from creating it as a directory)
cat /etc/ssl/certs/ca-certificates.crt certs/tls.crt > certs/ca-bundle.crt
```

Place `tls.crt`, `tls.key`, `keycloak.p12`, `sips-connect.pfx`, and `ca-bundle.crt` in the `certs/` directory as referenced in `docker-compose.yml`.

## Setting File & Directory Permissions (Linux)

Because the containers run as non-root users (`sips-connect` UID `1654`, `keycloak` UID `1000`, `portal` non-root), run the following commands from the `Connect.Deployment` directory **before** `docker compose up -d`:

```sh
# Ensure required writable directories exist
mkdir -p certs keys logs ui-runtime-config

# Make certificates readable by containers
chmod 755 certs
chmod 644 certs/tls.crt certs/tls.key certs/keycloak.p12 certs/sips-connect.pfx certs/ca-bundle.crt

# Make mounted config & data files writable by containers (for UI config/API key updates and CoreBank persistence)
chmod 666 appsettings.json jsonAdapter.json db.json ui-config/settings.json

# Make Data Protection keys, logs, and portal runtime config directories writable
chmod -R 777 keys logs ui-runtime-config
```

*(If any files or folders were previously created by `root`/Docker, prefix the `chmod` commands with `sudo`.)*

---
## Deployment Steps

1. **Clone the Repository**: Open your terminal and run the following command to clone the SIPS Connect Platform repository:

   ```bash
   git clone https://github.com/SPS-SIPS/Connect.Deployment.git
   ```

2. **Navigate to the Project Directory**: Change into the project directory:
   ```bash
   cd Connect.Deployment
   ```
3. **Configure Environment Variables**: Copy the provided `.env.example` file to `.env` in the root directory of the project:

   ```bash
   cp .env.example .env
   ```

   Then edit the `.env` file and update the variables for your environment. The most important variables are explained at the top of this README.
4. **Generate Certificates & Set Permissions**: Follow the **Generating Self-Signed Certificates for HTTPS** and **Setting File & Directory Permissions (Linux)** sections above before starting the containers.
5. **Start the Services**: Use Docker Compose to start the services defined in the `docker-compose.yml` file:
   ```bash
   docker-compose up -d or docker compose up -d 
   ```
6. **Access the Application**: Once the services are up and running, access the applications using your host machine's IP address and the ports you configured in your `.env` file. For example:

    - **SIPS Connect API (Swagger):**  
       `http://<HOST_MACHINE_IP>:<SIPS_CONNECT_PORT>/swagger/index.html`
    - **SIPS Connect API (HTTPS):**  
       `https://<HOST_MACHINE_IP>:<SIPS_CONNECT_HTTPS_PORT>/swagger/index.html`
    - **Keycloak Admin Console:**  
       `https://<HOST_MACHINE_IP>:<IDP_PORT>/`
    - **Grafana Dashboard:**  
       `http://<HOST_MACHINE_IP>:<GRAFANA_PORT>/`

    Replace `<HOST_MACHINE_IP>` and the port variables with the values you set in your `.env` file. The CoreBank Simulator Swagger UI is available at `http://<HOST_MACHINE_IP>:<CB_PORT>/swagger/index.html`; use the configured test API key and secret when authorizing.
