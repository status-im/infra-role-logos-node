# Description

This role provisions a [Logos Node](https://github.com/logos-co/logos-liblogos) running `logctl` with configurable modules. It deploys a containerized Logos Node via Docker Compose with support for module loading, Consul service registration, and container monitoring.

Three modules are supported, each with its own config template, node info query and Consul service registration:

* `delivery_module` - wraps `libwaku` from [logos-delivery](https://github.com/logos-messaging/logos-delivery), provides Waku protocols (relay, store, filter, lightpush, mix) over TCP
* `storage_module` - content-addressed storage over TCP
* `blockchain_module` - cryptarchia consensus over QUIC

A node can run any combination of them. The `logos.dev` fleet runs one module per host for independent debugging, `logos.test` runs all three on combined nodes.

# Configuration

## Modules

Modules and their startup calls are configured via:
```yaml
logos_node_modules: ['delivery_module']
logos_node_module_calls:
  - 'delivery_module createNode @/conf/waku_config.json'
  - 'delivery_module start'
```

Base modules are always loaded before user modules:
```yaml
logos_node_base_modules: ['openmetrics']
```

Per-module tasks are enabled automatically based on `logos_node_modules`.

## Delivery Module

Generate node identity with `openssl rand -hex 32`:
```yaml
logos_node_delivery_key: '0d1755b09217d0a8a44e0adecd7d675c515c3f1675300c956bb6ec53dde6a45f'
logos_node_delivery_mix_key: '10acb834c1c3407f331d834fceabf69b5045edf7aaaa39ac0e07b6f7f3b9afdb'
```

Protocols are defined as a single list, used both for templating the JSON config and for the Consul `protocols` metadata read by `wakucanary`:
```yaml
logos_node_delivery_protocols_enabled: ['relay', 'store', 'filter', 'lightpush', 'mix']
```

Discovery mechanisms are separate from protocols:
```yaml
logos_node_delivery_discv5: true
logos_node_delivery_kad_discovery: true
```

Store protocol requires a PostgreSQL connection:
```yaml
logos_node_delivery_store_db_url: 'postgres://user:pass@db-host:5432/dbname'
logos_node_delivery_store_retention_policy: 'size:1GB'
```

Kademlia bootstrap nodes are configured as a list of peer multiaddresses:
```yaml
logos_node_delivery_kad_bootstrap_nodes:
  - '/dns4/node1.example.com/tcp/30303/p2p/16Uiu2HAm...'
  - '/dns4/node2.example.com/tcp/30303/p2p/16Uiu2HAm...'
```

Kademlia can run in `libp2p_module` instead of in-process. It listens on its own port with its own key, so the bootstrap nodes are other nodes' `libp2p_module` addresses:
```yaml
logos_node_delivery_kad_discovery: false
logos_node_delivery_kad_discovery_plugin_enabled: true
logos_node_libp2p_key: '0802122036368a89399b7fd00d6080b169118c12e8bda28b4fddf85d43153698ea8abfe9'
logos_node_delivery_kad_bootstrap_nodes:
  - '/dns4/node1.example.com/tcp/30304/p2p/16Uiu2HAm...'
```
The key is a hex protobuf secp256k1 key, e.g. `08021220$(openssl rand -hex 32)`. The image must be built with `LIBP2P_VERSION`.

`libp2p_module` has its own connection limits. Once inbound is full it resets every new connection:
```yaml
logos_node_libp2p_max_connections: 300
logos_node_libp2p_max_in_connections: 250
logos_node_libp2p_max_out_connections: 50
```

RLN is configured through the delivery module's presets file; the delivery module loads `liblogos_rln_module` itself. The node config has no `preset`, so the file sets the `""` entry:
```yaml
logos_node_delivery_rln_enabled: true
logos_node_delivery_rln_validation_enabled: false
logos_node_delivery_rln_registry_id: 'logos:testnet:<64 hex>'
logos_node_delivery_rln_epoch_size_sec: 600
logos_node_delivery_rln_sequencer_url: 'https://testnet.lez.logos.co/'
```
The image must be built with `RLN_VERSION`.

Websocket with TLS:
```yaml
logos_node_delivery_websocket_enabled: true
logos_node_delivery_websocket_secure_enabled: true
logos_node_delivery_websocket_domain: '{{ dns_entry }}'
```

## Storage Module

Generate node identity with `printf '08021220'; openssl rand -hex 32`
```yaml
logos_node_storage_key: '08021220a11d9bb56903e5a15184a6fd77299885658ba1abe50773a0ce1aa702252dd7f2'
```

After first node running - others can use it to bootstrap:
```yaml
logos_node_storage_bootstrap_nodes: ['spr:ABCDEF']
```

Content can be preloaded nodes via `logos_node_storage_preload_content`.

## Blockchain Module

Unlike the other two, the blockchain module uses a YAML config templated from Vault keys, and QUIC transport:
```yaml
logos_node_blockchain_deployment: 'devnet'
logos_node_blockchain_initial_peers: []
```

# Monitoring

## Consul

Each enabled module registers its own Consul services with health checks and metadata. Delivery nodes additionally expose `cluster-id` and `protocols` metadata, which the [Kuma canary](https://canary.infra.status.im) uses to build `wakucanary` checks.

## Container monitor

There's a [container monitor service](./MONITOR.md) that watches Docker events and updates Consul metadata on container restarts.
```yaml
logos_node_monitor_enabled: true
```

# Usage

You can re-create containers on the host using:
```
cd /docker/logos-node
docker-compose --compatibility up -d --force-recreate
```
Which will use the `docker-compose.yml` file in that directory.

Node info can be queried directly from a running module:
```
docker exec logos-node logctl --config-dir /var/lib/logos/config call delivery_module getAvailableNodeInfoIDs
docker exec logos-node logctl --config-dir /var/lib/logos/config call delivery_module getNodeInfo PeerId
```
# Requirements

Due to being part of Status infra this role assumes availability of certain things:

* Docker for running containers
* [Docker user namespace remapping](https://docs.docker.com/engine/security/userns-remap/) with `dockremap` user
* [Watchtower](https://github.com/containrrr/watchtower) for updating Docker images
* The [`iptables-persistent`](https://zertrin.org/projects/iptables-persistent/) module

# Known Limitations

* Modules expose no Prometheus scrape endpoint of their own - the `openmetrics` base module aggregates metrics from all loaded modules into a single endpoint.
* The blockchain module API only responds once initial block download completes, so its health check reports unhealthy while a node is still syncing.
