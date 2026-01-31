# 🖥️ Wstunnel Server

A modular Docker Compose configuration system for [wstunnel](https://github.com/erebe/wstunnel) server - a fast WebSocket tunnel that accepts client connections and forwards traffic to target destinations. Supports multiple deployment environments and SSL automation.

> **ℹ️ Note**: This project uses [wstunnel](https://github.com/erebe/wstunnel) by [Erebe](https://github.com/erebe) - a fast and reliable WebSocket tunnel supporting TCP, UDP, and SOCKS5 proxying.

## 🏗️ Architecture

Wstunnel Server accepts WebSocket connections from clients and tunnels traffic:

```mermaid
graph LR
    subgraph "Client Side"
        Client[Wstunnel Client]
        App[Application]
    end
    
    subgraph "Server Side"
        WS[Wstunnel Server<br/>:8080]
    end
    
    subgraph "Target Services"
        Target[Target Service]
    end
    
    App -->|SOCKS5/TCP/UDP| Client
    Client -->|WebSocket| WS
    WS -->|TCP/UDP| Target
```

**How it works:**

1. **Wstunnel Server** runs on a publicly accessible host, listening for WebSocket connections
2. **Wstunnel Client** connects to the server and exposes local ports
3. **Applications** connect to the client via SOCKS5, TCP, or UDP
4. Traffic is tunneled through WebSocket connections to the server, then forwarded to targets

## 🚀 Quick Start

### 1. Build Configurations

Generate all configurations using [stackbuilder](https://github.com/zyrakq/stackbuilder):

```bash
cd src/wstunnel-server
sb build
```

This creates ready-to-use Docker Compose configurations in the `build/` directory.

### 2. Deploy

Navigate to your chosen configuration and deploy:

```bash
# Example: deploy with simple port forwarding
cd build/forwarding
cp .env.example .env
# Edit .env with your values
docker compose up -d
```

## 📁 Project Structure

```sh
src/wstunnel-server/
├── components/              # Source Docker Compose components
│   ├── base/               # Core wstunnel-server service
│   └── environments/       # Environment configurations
│       ├── devcontainer/  # Development with workspace network
│       ├── forwarding/    # Direct port forwarding
│       ├── letsencrypt/   # Production with Let's Encrypt SSL
│       └── step-ca/       # Production with Step CA SSL
├── build/                 # Generated configurations (created by sb build)
└── stackbuilder.toml      # Build configuration
```

## 🔧 Available Configurations

### Environments

| Environment | Description | Use Case | Network |
| ----------- | ----------- | -------- | ------- |
| **devcontainer** | Development environment | Local development in VS Code devcontainer | `workspace-network` |
| **forwarding** | Port forwarding | Simple local deployment with direct port access | Direct port mapping (8080:8080) |
| **letsencrypt** | Let's Encrypt SSL | Production with public domain | `letsencrypt-network` |
| **step-ca** | Step CA SSL | Production with local CA or internal domain | `step-ca-network` |

Generated configurations are available in the `build/` directory after running `sb build`.

## 🔧 Environment Variables

### Base Configuration

Core settings for wstunnel server (from [`components/base/.env.example`](components/base/.env.example)):

| Variable | Description | Default | Required |
| -------- | ----------- | ------- | -------- |
| `COMPOSE_PROJECT_NAME` | Docker Compose project name | `wstunnel` | No |
| `IMAGE` | Wstunnel Docker image | `ghcr.io/erebe/wstunnel:latest` | No |
| `RUST_LOG` | Log level (ERROR, WARN, INFO, DEBUG, TRACE) | `INFO` | No |
| `SERVER_PROTOCOL` | Server protocol (ws or wss) | `wss` | No |
| `SERVER_LISTEN` | Listen address | `[::]` | No |
| `SERVER_PORT` | Server port | `8080` | No |
| `WSTUNNEL_RESTRICT_HTTP_UPGRADE_PATH_PREFIX` | Secret path prefix for connection | `<random>` | Yes |
| `LOG_MAX_SIZE` | Maximum log file size | `10m` | No |
| `LOG_MAX_FILE` | Maximum number of log files | `3` | No |
| `LOG_COMPRESS` | Compress log files | `true` | No |

**Important**: The `WSTUNNEL_RESTRICT_HTTP_UPGRADE_PATH_PREFIX` acts as a shared secret between client and server. Clients must use this prefix to establish connections.

### Environment-Specific Configuration

#### Let's Encrypt Environment

For production deployments with public domains (from [`components/environments/letsencrypt/.env.example`](components/environments/letsencrypt/.env.example)):

| Variable | Description | Example |
| -------- | ----------- | ------- |
| `VIRTUAL_PORT` | Internal port for nginx-proxy | `8080` |
| `VIRTUAL_HOST` | Public domain name | `wstunnel.example.com` |
| `VIRTUAL_PROTO` | Protocol for proxy (https) | `https` |
| `LETSENCRYPT_HOST` | Domain for SSL certificate | `wstunnel.example.com` |
| `LETSENCRYPT_EMAIL` | Email for certificate registration | `admin@example.com` |

**Network**: Connects to external `letsencrypt-network` (requires [Let's Encrypt Manager](../ssl-automation/letsencrypt-manager))

#### Step CA Environment

For local deployments with trusted certificates (from [`components/environments/step-ca/.env.example`](components/environments/step-ca/.env.example)):

| Variable | Description | Example |
| -------- | ----------- | ------- |
| `VIRTUAL_PORT` | Internal port for nginx-proxy | `8080` |
| `VIRTUAL_HOST` | Local domain name | `wstunnel.local` |
| `VIRTUAL_PROTO` | Protocol for proxy (https) | `https` |
| `LETSENCRYPT_HOST` | Domain for SSL certificate | `wstunnel.local` |
| `LETSENCRYPT_EMAIL` | Email for certificate registration | `admin@example.com` |

**Network**: Connects to external `step-ca-network` (requires [Step CA Manager](../ssl-automation/step-ca-manager))

#### Forwarding Environment

For simple local deployments with direct port access:

**Ports**: Maps port `8080:8080` directly to host
**Network**: Uses only internal network

#### Devcontainer Environment

For development in VS Code devcontainer:

**Network**: Connects to external `workspace-network`
**Ports**: No port mapping (access through network)

## 🔗 Integration with SSL Automation

For production deployments, wstunnel server can be secured with SSL certificates.

### Let's Encrypt Setup

1. **Deploy Let's Encrypt Manager** using [Let's Encrypt Manager](../ssl-automation/letsencrypt-manager)
2. **Use letsencrypt environment**: Deploy wstunnel-server with `build/letsencrypt/` configuration
3. **Configure domain**: Set `VIRTUAL_HOST` and `LETSENCRYPT_HOST` to your public domain

### Step CA Setup

1. **Deploy Step CA Manager** using [Step CA Manager](../ssl-automation/step-ca-manager)
2. **Use step-ca environment**: Deploy wstunnel-server with `build/step-ca/` configuration
3. **Configure domain**: Set `VIRTUAL_HOST` and `LETSENCRYPT_HOST` to your local domain

## 💻 Client Connection

After deploying the server, configure the [wstunnel client](../wstunnel-client) to connect:

```bash
# Example client .env configuration
SERVER_ADDRESS=wss://wstunnel.example.com:443
WSTUNNEL_HTTP_UPGRADE_PATH_PREFIX=your-secret-prefix
CLIENT_PROTOCOL=socks5
CLIENT_PORT=8888
```

See [Wstunnel Client documentation](../wstunnel-client/README.md) for details.

## 🛠️ Development

### Adding New Components

1. **New Environment**: Create directory in [`components/environments/`](components/environments/) with `docker-compose.yml` and optional `.env.example`
2. **Update Configuration**: Modify [`stackbuilder.toml`](stackbuilder.toml) to include new environment
3. **Rebuild**: Run `sb build` to regenerate configurations

### Modifying Components

1. Edit files in [`components/`](components/)
2. Run `sb build` to regenerate all configurations
3. The [`build/`](build/) directory will be completely recreated
4. User `.env` files are preserved during rebuilds

## 📝 Notes

- The [`build/`](build/) directory is automatically generated - do not edit manually
- User `.env` files are preserved during rebuilds
- All configurations are built from [`stackbuilder.toml`](stackbuilder.toml) specification
- The `WSTUNNEL_RESTRICT_HTTP_UPGRADE_PATH_PREFIX` variable serves as authentication - keep it secret
- Use `wss://` (WebSocket Secure) protocol for production deployments

## 🔗 Related Projects

- **[wstunnel](https://github.com/erebe/wstunnel)** - Original wstunnel project by Erebe
- **[wstunnel-client](../wstunnel-client)** - Client-side Docker configuration
- **[stackbuilder](https://github.com/zyrakq/stackbuilder)** - Tool for building modular Docker Compose configurations

## 📄 License

This project is dual-licensed under:

- [Apache License 2.0](../../LICENSE-APACHE)
- [MIT License](../../LICENSE-MIT)
