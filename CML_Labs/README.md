# CML_Labs

CML lab topologies and example device configurations for lab and Network as Code work.

| Path | Contents |
|---|---|
| `Topologies/` | CML topology files (import into CML) |
| `Customer Config Examples/` | Example device configs |

## Topologies

- `CAT8000v_DMVPN_with_PKI_and_BGP_Topology_v0.2.yaml` is the latest version.
- `CAT8000v_DMVPN_with_PKI_and_BGP_Topology_v0.1.yaml` is the earlier version, kept for reference.

### Before importing into CML

The IKEv2/IPsec pre-shared key is set to the placeholder `REPLACE_WITH_PSK` on the five routers that define a keyring. Replace it with a lab key of your choice (the value must match across routers) before importing, or the DMVPN tunnels will not come up. Do not commit the real value.
