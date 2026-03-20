
My project in 2024

# Network
Designed and deployed network for the cluster in our lab
- 9(=5+2+2) racks across 3 sites
- management fabric
  - OSPF over WireGuard site-to-site
  - 1-10G leaf-spine for each site
- data fabric (for 5-rack site)
  - OSPF + ECMP leaf-spine with L3 HW offloading
  - 10-100G with jumbo frame

# Storage
- Deployed all-flash Ceph storage cluster in data fabric
- Whole rack, 10 nodes, 4+2 EC, 70 TiB

# Management
Deployed management system for the whole cluster
- monitoring via node-exporter, Prometheus and Grafana
- automatic alert using Grafana and Discord webhook
- on-demand resources as-user-want via canonical MAAS
