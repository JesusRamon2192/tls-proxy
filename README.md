# TLS Proxy

> Intercepting TLS traffic, upgrading legacy connections, or filtering HTTPS requests via SSL Bump.

## Overview

This project provides a Dockerized Squid Proxy configured for TLS interception (SSL Bump). It allows you to intercept, monitor, or upgrade encrypted HTTPS traffic using a custom-built version of Squid (v5.7) running on Debian 11.

## Architecture

The project consists of a standalone Docker container built via `docker-compose`. The proxy image is compiled from source to include all necessary SSL/TLS modules:
- `--enable-ssl`
- `--with-openssl`
- `--enable-ssl-crtd`

## Setup and Configuration

The proxy relies on external configuration files mapped from the host system. Before running the proxy, ensure the following files and directories exist in `/home/jesus/docker/app_data/tls-proxy/`:

- `squid.conf`: The main configuration file for Squid.
- `allow_websites.txt`: A file to define allowed domains/websites for filtering (used within your ACLs).
- `certs/`: A directory containing the SSL certificates required for SSL Bumping to work.

### Port Configuration

By default, the `docker-compose.yaml` exposes the proxy service on port **6081**.

## Running the Proxy

To build and start the proxy in the background, run:

```bash
docker compose up -d --build
```

To view the running logs:

```bash
docker compose logs -f
```

## How it works

The proxy uses the **ssl_bump** feature of Squid. It terminates the incoming TLS connection from the client (using a certificate from the mapped `certs/` directory that must be trusted by the client) and establishes a new, potentially upgraded TLS connection to the destination server.

*Note: Intercepting TLS traffic requires the client device to trust the Certificate Authority (CA) certificate generated and used by the proxy.*
