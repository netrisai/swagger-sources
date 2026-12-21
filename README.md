# Netris API Swagger Sources

OpenAPI 3.0 specifications for the [Netris](https://www.netris.ai/) Controller REST API. Each file describes one API resource: its endpoints, request bodies, and response schemas.

The specifications are the reference for the API clients built on top of the controller:

- [netriswebapi](https://github.com/netrisai/netriswebapi): Go SDK for the Netris Controller API
- [terraform-provider-netris](https://github.com/netrisai/terraform-provider-netris): Terraform provider for Netris

## Table of Contents

- [Versioning](#versioning)
- [Repository Layout](#repository-layout)
- [Specifications](#specifications)
- [Authentication](#authentication)
- [Viewing the Specifications](#viewing-the-specifications)
- [Contributing](#contributing)

## Versioning

Every Netris Controller release has its own branch, named after the release (for example `v4.22.0`, `v4.23.0`). Use the branch that matches your controller version: endpoints and schemas differ between releases.

## Repository Layout

```
.
├── v1/   # V1 API, served under /api/
└── v2/   # V2 API, served under /api/v2/
```

## Specifications

### V1

| File | Resource | Base path |
| --- | --- | --- |
| [v1/acl.yaml](v1/acl.yaml) | ACL | `/api/acl` |
| [v1/apilogs.yaml](v1/apilogs.yaml) | API Logs | `/api/apilogs` |
| [v1/inventoryprofiles.yaml](v1/inventoryprofiles.yaml) | Inventory Profiles | `/api/inventoryProfiles` |
| [v1/loginwhitelist.yaml](v1/loginwhitelist.yaml) | Login White List | `/api/loginwhitelist` |
| [v1/routes.yml](v1/routes.yml) | Routes | `/api/routes` |
| [v1/sites.yaml](v1/sites.yaml) | Sites | `/api/sites` |

### V2

| File | Resource | Base path |
| --- | --- | --- |
| [v2/dhcp-option-set.yaml](v2/dhcp-option-set.yaml) | DHCP Option Sets | `/api/v2/dhcp-option-set` |
| [v2/ebgp.yaml](v2/ebgp.yaml) | E-BGP | `/api/v2/ebgp` |
| [v2/iface-reservation.yaml](v2/iface-reservation.yaml) | Interface Reservation | `/api/v2/reservation/iface` |
| [v2/inventory.yaml](v2/inventory.yaml) | Inventory | `/api/v2/hw` |
| [v2/ip-reservation.yaml](v2/ip-reservation.yaml) | IP Reservation | `/api/v2/reservation/ip` |
| [v2/ipam.yaml](v2/ipam.yaml) | IPAM | `/api/v2/ipam` |
| [v2/l4lb.yaml](v2/l4lb.yaml) | L4 Load Balancer | `/api/v2/l4lb` |
| [v2/link.yaml](v2/link.yaml) | Link | `/api/v2/link` |
| [v2/nat.yaml](v2/nat.yaml) | NAT | `/api/v2/nat` |
| [v2/network-interfaces.yaml](v2/network-interfaces.yaml) | Network Interfaces | `/api/v2/ports` |
| [v2/nos-images.yaml](v2/nos-images.yaml) | NOS Images | `/api/v2/nos-images` |
| [v2/nvlink-ledger.yaml](v2/nvlink-ledger.yaml) | NVLink Ledger | `/api/v2/nvlinkledger` |
| [v2/pkeyledger.yaml](v2/pkeyledger.yaml) | Pkey Ledger | `/api/v2/pkeyledger` |
| [v2/server-cluster-templates.yaml](v2/server-cluster-templates.yaml) | Server Cluster Templates | `/api/v2/server-cluster-template` |
| [v2/server-cluster.yaml](v2/server-cluster.yaml) | Server Cluster | `/api/v2/server-cluster` |
| [v2/sites.yaml](v2/sites.yaml) | Sites | `/api/v2/sites` |
| [v2/topology.yaml](v2/topology.yaml) | Topology | `/api/v2/topology` |
| [v2/v-net-unmanaged.yaml](v2/v-net-unmanaged.yaml) | V-Net Unmanaged | `/api/v2/vnet-unmanaged` |
| [v2/v-net.yaml](v2/v-net.yaml) | V-Net | `/api/v2/vnet` |
| [v2/vlan-reservation.yaml](v2/vlan-reservation.yaml) | VLAN Reservation | `/api/v2/reservation/vlan` |
| [v2/vpc-peering.yaml](v2/vpc-peering.yaml) | VPC Peering | `/vpc-peering` |
| [v2/vpc.yaml](v2/vpc.yaml) | VPC | `/api/v2/vpc` |
| [v2/vxlan-reservation.yaml](v2/vxlan-reservation.yaml) | VXLAN Reservation | `/api/v2/reservation/vxlan` |
| [v2/ztp.yaml](v2/ztp.yaml) | ZTP | `/api/v2/ztp` |

## Authentication

The controller API uses session cookie authentication. The specifications that declare a security scheme define it as `cookieAuth`: an API key sent in a cookie. Log in to the controller and send the session cookie it returns with every request.

## Viewing the Specifications

The files are standard OpenAPI 3.0 documents and open in any OpenAPI tool, such as [Swagger Editor](https://editor.swagger.io/) or Swagger UI.

To browse a specification locally with Swagger UI in Docker, run from the repository root:

```bash
docker run --rm -p 8080:8080 -e SWAGGER_JSON=/specs/v2/vpc.yaml -v "$PWD":/specs swaggerapi/swagger-ui
```

Then open http://localhost:8080. Replace `v2/vpc.yaml` with the file you need.

## Contributing

1. Branch from the release branch you are changing, using the `feat@<topic>` or `fix@<topic>` naming.
2. Add or update the specification in `v1/` or `v2/`, keeping one resource per file.
3. Commit using the `type(section): message (NET-ID)` format, for example `feat(inventory-profiles): add RTX PRO 6000 reference architecture (NET-3013)`.
4. Open a pull request against the release branch.
