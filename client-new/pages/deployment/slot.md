---
title: Deploying with Slot
description: Learn how to deploy your Dojo project using Slot, including authentication, configuration, Katana deployment, and setting up a Torii indexer.
---

# Deploying with Slot

This guide shows you how to deploy a Dojo project using Slot, covering authentication, Katana deployment, project migration, Torii setup, and monitoring.

## Prerequisites

Before you start, ensure you have:

- A Dojo project. Create one with:
  ```bash
  sozo init my-dojo-game && cd my-dojo-game
  ```
- [Dojo CLI](https://book.dojoengine.org/getting-started/installation.html) installed via `dojoup`.
- A Slot account ([sign up](https://slot.dojoengine.org)).
- Basic knowledge of Starknet and Cairo.

> **Note**: Run `dojoup` to ensure you’re using the latest Dojo version.

## Authentication

Authenticate with Slot to manage deployments.

1. **Log in**:
   ```bash
   slot auth login
   ```
   This opens a browser to log in, creating a credentials file at `~/Library/Application Support/slot/credentials.json` (macOS), `~/.slot/credentials.json` (Linux), or `%APPDATA%slotcredentials.json` (Windows).

2. **Troubleshoot**:
   If authentication fails, remove stale credentials:
   ```bash
   rm ~/Library/Application Support/slot/credentials.json
   ```
   For Linux or Windows, use the paths above. Then, rerun `slot auth login`.

**Success Output**:
```bash
Successfully authenticated with Slot.
```

## Deploying Katana

Katana is a Starknet sequencer for your Dojo world. Slot provides a managed instance with an RPC endpoint.

1. **Create Deployment**:
   Deploy a Katana instance named `my-dojo-game`:
   ```bash
   slot deployments create my-dojo-game katana
   ```
   This returns an RPC URL (e.g., `https://api.slot.dojoengine.org/rpc/my-dojo-game`).

2. **Configure Project**:
   Update `Scarb.toml` with the RPC URL and account details from Katana logs (see [Monitoring](#monitoring)):
   ```toml
   [tool.dojo.env]
   rpc_url = "https://api.slot.dojoengine.org/rpc/my-dojo-game"
   account_address = "YOUR_ACCOUNT_ADDRESS"
   private_key = "YOUR_PRIVATE_KEY"
   ```
   > **Important**: Each Katana slot uses a unique account seed. Do not reuse accounts across slots.

**Success Output**:
```bash
Katana deployment 'my-dojo-game' created successfully.
RPC URL: https://api.slot.dojoengine.org/rpc/my-dojo-game
```

## Building and Migrating

Build and migrate your project to deploy the world contract.

1. **Build**:
   Compile your project:
   ```bash
   sozo build
   ```

2. **Migrate**:
   Deploy the world contract to Katana:
   ```bash
   sozo migrate
   ```

**Success Output**:
```bash
🎉 Successfully migrated World at address 0x1234...abcd
✨ Updating manifest.json...
✨ Done.
```
Save the `WORLD_ADDRESS` (e.g., `0x1234...abcd`) for Torii.

## Deploying Torii

Torii indexes your world’s state for querying via GraphQL or gRPC.

1. **Create Deployment**:
   Deploy a Torii instance:
   ```bash
   slot deployments create my-dojo-game torii --world 0x1234...abcd --rpc https://api.slot.dojoengine.org/rpc/my-dojo-game --start-block 1
   ```
   - `--world`: Your world contract address from `sozo migrate`.
   - `--rpc`: The Katana RPC URL.
   - `--start-block 1`: Indexes from the first block for new deployments.

2. **Get Endpoints**:
   Slot provides GraphQL (e.g., `https://api.slot.dojoengine.org/graphql/my-dojo-game`) and gRPC endpoints.

**Success Output**:
```bash
Torii deployment 'my-dojo-game' created successfully.
GraphQL: https://api.slot.dojoengine.org/graphql/my-dojo-game
gRPC: grpc://api.slot.dojoengine.org/my-dojo-game
```

## Monitoring

Monitor your deployments to ensure they’re running.

1. **Katana Logs**:
   Stream logs to check account details and transactions:
   ```bash
   slot deployments logs my-dojo-game katana -f
   ```

2. **Torii Logs**:
   Stream logs to verify indexing:
   ```bash
   slot deployments logs my-dojo-game torii -f
   ```

3. **Verify Torii**:
   Query the GraphQL endpoint:
   ```graphql
   query {
     worlds {
       id
       events {
         id
       }
     }
   }
   ```
   Test with `curl`:
   ```bash
   curl -X POST https://api.slot.dojoengine.org/graphql/my-dojo-game -H "Content-Type: application/json" -d '{"query":"query { worlds { id events { id } } }"}'
   ```
   Check for your world’s `id` (e.g., `0x1234...abcd`) and events.

**Success Output**:
```bash
[KATANA] Sequencer running at block 1...
[TORII] Indexing world 0x1234...abcd from block 1...
```

## Next Steps

Your Dojo game is deployed! Your Katana instance is running, your world is live, and Torii is ready for queries. Build your game logic and interact via GraphQL or gRPC endpoints.