# Official Google Cloud Icons for drawio

drawio ships the Google Cloud stencil set as `mxgraph.gcp2.*`. Always use `shape=mxgraph.gcp2.<name>` — without it the cell renders as a plain rectangle.

There is no `gcp3` / `gcpicons` library in drawio. `mxgraph.gcp.*` (no `2`) exists but only contains a handful of legacy category shapes — **do not use it**.

## Mandatory icon-cell style

Every icon cell uses this template — only `fillColor` and `shape` change:

```
sketch=0;html=1;aspect=fixed;strokeColor=none;shadow=0;dashed=0;fillColor=#4285F4;shape=mxgraph.gcp2.<NAME>;
```

The gcp2 stencils are **single-color silhouettes**, not the multicolor product logos. Pick the fill by service family so the diagram reads at a glance:

| Family | fillColor | Applies to |
|--------|-----------|-----------|
| Compute / networking / app | `#4285F4` (Google blue) | Compute Engine, GKE, VPC, Cloud Router, LB, DNS, CDN, Interconnect, VPN, App Engine/Cloud Run |
| Security & identity | `#EA4335` (red) | Cloud Armor, firewall rules/NGFW, IAM, KMS, SCC, IAP, Secure Web Proxy |
| Storage & data | `#34A853` (green) | Cloud Storage, Cloud SQL, BigQuery, Pub/Sub, Spanner, Bigtable, Cloud NAT gateway |
| Operations & CI/CD | `#F9AB00` (amber) | Cloud Logging, Cloud Monitoring, Cloud Build, Artifact Registry |
| External / on-prem | `#5F6368` (grey) | Internet, users, on-prem datacenter, edge routers |

Keep the mapping consistent across a diagram — an icon's color is information, not decoration.

## Verified shape names

All confirmed present in the drawio 29.x stencil set and rendered in `assets/example-landing-zone.drawio`.

### Networking

| Component | Shape name |
|-----------|-----------|
| VPC network | `mxgraph.gcp2.virtual_private_cloud` |
| Generic network / NCC hub | `mxgraph.gcp2.cloud_network` |
| Cloud Router | `mxgraph.gcp2.cloud_router` |
| Cloud Load Balancing (all LB flavors) | `mxgraph.gcp2.cloud_load_balancing` |
| Cloud DNS | `mxgraph.gcp2.cloud_dns` |
| Cloud CDN | `mxgraph.gcp2.cloud_cdn` |
| Dedicated Interconnect | `mxgraph.gcp2.dedicated_interconnect` |
| Partner Interconnect | `mxgraph.gcp2.partner_interconnect` |
| Cloud VPN / HA VPN | `mxgraph.gcp2.cloud_vpn` |
| NAT / egress gateway | `mxgraph.gcp2.gateway` |
| Routes | `mxgraph.gcp2.cloud_routes` |
| External IP addresses | `mxgraph.gcp2.cloud_external_ip_addresses` |
| Premium / Standard network tier | `mxgraph.gcp2.premium_network_tier` · `mxgraph.gcp2.standard_network_tier` |

There is no dedicated Cloud NAT, NCC, or Private Service Connect stencil. Use `gateway` for Cloud NAT, `cloud_network` for the NCC hub, and `cloud_load_balancing` (or an unfilled circle) for a PSC endpoint — label them explicitly.

### Security & identity

| Component | Shape name |
|-----------|-----------|
| Cloud Armor | `mxgraph.gcp2.cloud_armor` |
| VPC firewall rules / Cloud NGFW | `mxgraph.gcp2.cloud_firewall_rules` |
| Identity-Aware Proxy / BeyondCorp | `mxgraph.gcp2.identity_aware_proxy` · `mxgraph.gcp2.beyondcorp` |
| Cloud IAM | `mxgraph.gcp2.cloud_iam` |
| Cloud KMS | `mxgraph.gcp2.key_management_service` |
| Security Command Center | `mxgraph.gcp2.cloud_security_command_center` |
| Web Security Scanner / Secure Web Proxy | `mxgraph.gcp2.cloud_security_scanner` |
| Data Loss Prevention | `mxgraph.gcp2.data_loss_prevention_api` |
| Security key enforcement | `mxgraph.gcp2.security_key_enforcement` |

### Compute & containers

| Component | Shape name |
|-----------|-----------|
| Compute Engine (VM / MIG) | `mxgraph.gcp2.compute_engine` |
| GKE (Google Kubernetes Engine) | `mxgraph.gcp2.container_engine` |
| App Engine / Cloud Run | `mxgraph.gcp2.app_engine` |
| Cloud Functions | `mxgraph.gcp2.cloud_functions` |
| Cloud Build | `mxgraph.gcp2.container_builder` |
| Artifact / Container Registry | `mxgraph.gcp2.container_registry` |
| Persistent Disk | `mxgraph.gcp2.persistent_disk` |
| Container-Optimized OS | `mxgraph.gcp2.container_optimized_os` |

There is no Cloud Run stencil — use `app_engine` and label it "Cloud Run".

### Storage, data & analytics

| Component | Shape name |
|-----------|-----------|
| Cloud Storage | `mxgraph.gcp2.cloud_storage` |
| Cloud SQL | `mxgraph.gcp2.cloud_sql` |
| Cloud Spanner | `mxgraph.gcp2.cloud_spanner` |
| Cloud Bigtable | `mxgraph.gcp2.cloud_bigtable` |
| Firestore / Datastore | `mxgraph.gcp2.cloud_datastore` |
| Memorystore | `mxgraph.gcp2.cloud_memorystore` |
| Filestore | `mxgraph.gcp2.cloud_filestore` |
| BigQuery | `mxgraph.gcp2.bigquery` |
| Pub/Sub | `mxgraph.gcp2.cloud_pubsub` |
| Dataflow · Dataproc · Composer | `mxgraph.gcp2.cloud_dataflow` · `cloud_dataproc` · `cloud_composer` |
| Looker / Looker Studio | `mxgraph.gcp2.data_studio` |

There is no Looker stencil — `data_studio` is the BI/reporting shape in the set. Use it and label it "Looker"; fill it green like the rest of the data family.

### Operations & management

| Component | Shape name |
|-----------|-----------|
| Cloud Logging | `mxgraph.gcp2.logging` |
| Cloud Monitoring | `mxgraph.gcp2.cloud_monitoring` |
| Error Reporting · Trace · Debugger | `mxgraph.gcp2.error_reporting` · `trace` · `debugger` |
| Deployment Manager / IaC | `mxgraph.gcp2.cloud_deployment_manager` |
| Cloud APIs | `mxgraph.gcp2.cloud_apis` |
| Apigee runtime / API platform | `mxgraph.gcp2.apigee_api_platform` |
| Apigee Analytics | `mxgraph.gcp2.api_analytics` |
| Apigee Advanced API Security (Sense) | `mxgraph.gcp2.apigee_sense` |

Apigee components split across two families: the runtime, API proxies and PSC attachment are blue (`#4285F4`, integration/app), Apigee Analytics is amber (`#F9AB00`, operations), and Advanced API Security is red (`#EA4335`).

### External entities

| Entity | Shape name |
|--------|-----------|
| Internet | `mxgraph.gcp2.internet_connection` |
| Users (public or corporate) | `mxgraph.gcp2.users` |
| On-prem datacenter | `mxgraph.gcp2.external_data_center` |
| Edge / MPLS router | `mxgraph.gcp2.network` |
| Other cloud / external resource | `mxgraph.gcp2.external_data_resource` |
| Laptop · phone · desktop | `mxgraph.gcp2.laptop` · `phone` · `monitor` |

Fill all external entities `#5F6368` so they read as "not Google Cloud".

## Verifying an unknown shape name

If you need a service not listed above, confirm the stencil exists before using it — a wrong name silently renders as an empty box:

```bash
strings -n 8 /Applications/draw.io.app/Contents/Resources/app.asar \
  | grep -o "mxgraph\.gcp2\.[0-9a-z_]*" | sort -u | grep <keyword>
```

(Linux: `/opt/drawio/resources/app.asar`; Windows: `C:\Program Files\draw.io\resources\app.asar`.) If nothing matches, pick the closest verified shape and rely on the text label — never invent a shape name.

## Sizing conventions (px)

| Icon role | Width × Height |
|-----------|---------------|
| VPC badge in a VPC header | 26 × 24 |
| Service icon inside a subnet | 42 × 38–40 |
| Edge-band / global service icon | 50 × 45–48 |
| NCC hub icon on the bar | 38 × 36 |
| Internet cloud | 90 × 70 |
| On-prem datacenter | 70 × 60 |
| Users | 55–60 × 50–55 |
| Edge router | 50 × 46 |

Always keep `aspect=fixed` — without it icons distort.
