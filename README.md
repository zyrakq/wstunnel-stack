# 🐳 Wstunnel Docker Stack

This project contains a collection of Docker configurations and compose files for running [wstunnel](https://github.com/erebe/wstunnel) - a tool to tunnel traffic over WebSocket connections.

> **ℹ️ Note**: This repository contains Docker configurations for [wstunnel](https://github.com/erebe/wstunnel) by [Erebe](https://github.com/erebe) - a fast and reliable WebSocket tunnel that supports TCP, UDP, and SOCKS5 proxying.

## 🧩 Components

### 🌐 Wstunnel Services

#### [🖥️ Wstunnel Server](src/wstunnel-server)

Server-side component that accepts WebSocket connections from clients and forwards traffic to target destinations. Supports multiple deployment environments including Let's Encrypt SSL and local CA certificates.
[Learn more about Wstunnel Server configuration](src/wstunnel-server/README.md).

#### [💻 Wstunnel Client](src/wstunnel-client)

Client-side component that creates WebSocket connections to the server and exposes local ports for SOCKS5, TCP, or UDP proxying.
[Learn more about Wstunnel Client configuration](src/wstunnel-client/README.md).

### 🔐 SSL Automation

#### [🔒 Let's Encrypt Manager](src/ssl-automation/letsencrypt-manager)

Automatic SSL certificate management from Let's Encrypt for production deployments. Provides seamless HTTPS integration for Docker containers using nginx-proxy and acme-companion.
[Learn more about Let's Encrypt Manager configuration](src/ssl-automation/letsencrypt-manager/README.md).

#### [🏠 Step CA Manager](src/ssl-automation/step-ca-manager)

Local domain stack with trusted self-signed certificates for virtual network deployments. Includes private CA management and local DNS resolution for development environments.
[Learn more about Step CA Manager configuration](src/ssl-automation/step-ca-manager/README.md).

## 🚀 Getting Started

To run the services, use the appropriate `docker-compose.yml` files in the subprojects. Make sure all environment variables are configured correctly.

Each service directory contains:

- 📋 Docker Compose configurations
- 🔧 Environment variable examples
- 📖 Detailed setup instructions
- 🛠️ Helper scripts for development and production

### Quick Start Example

```bash
# Start wstunnel server (forwarding mode)
cd src/wstunnel-server/build/forwarding
cp .env.example .env
# Edit .env with your settings
docker compose up -d

# Start wstunnel client
cd src/wstunnel-client
cp .env.example .env
# Edit .env with your server address
docker compose up -d
```

## 🏗️ Project Structure

```sh
├── src/
│   ├── wstunnel-server/      # Wstunnel server configurations
│   ├── wstunnel-client/      # Wstunnel client configuration
│   └── ssl-automation/       # SSL certificate automation
│       ├── letsencrypt-manager/ # Let's Encrypt SSL certificate management
│       └── step-ca-manager/     # Local CA and trusted certificates
```

## 🔗 Related Projects

- **[wstunnel](https://github.com/erebe/wstunnel)** - Original wstunnel project by Erebe
- **[stackbuilder](https://github.com/zyrakq/stackbuilder)** - Tool for building modular Docker Compose configurations

## 📄 License

This project is dual-licensed under:

- [Apache License 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)
