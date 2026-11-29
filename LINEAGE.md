# Lineage — podmesh-pve-plugin

## Universal Multi-Storage & Proxmox VE Plugin — v2.4.1 (2026-10-28)

- **Current Version**: `2.4.0`
- **Release Date**: `2026-10-28`
- **Extraction Origin (v2.4.1)**: Extracted from [`xavdp-pro/podmesh`](https://github.com/xavdp-pro/podmesh) (`packaging/proxmox/`) under the **SHAPER PHOENIX** modular architecture.
- **Companion Storage Engine**: [`xavdp-pro/podmesh-meshfs`](https://github.com/xavdp-pro/podmesh-meshfs) (`v2.4.1`)
- **Companion Lab Repository**: [`xavdp-pro/podmesh-pve-plugin-lab`](https://github.com/xavdp-pro/podmesh-pve-plugin-lab) (private)

## Evolution Summary

1. **v1.0–v2.0**: Developed inside `podmesh/packaging/proxmox` as `PVE::Storage::Custom::MeshFSPlugin`, adding dynamic `APIVER` detection, `PVE::JSONSchema` compatibility, and Merkle CoW snapshot hooks.
2. **v2.3.0 (2026-10-27)**: Extracted into standalone public repository `xavdp-pro/podmesh-pve-plugin` with dedicated Debian packaging (`podmesh-pve-plugin_2.3.0_all.deb`) and 1-click installer (`bin/install-pve-plugin.sh`).
3. **v2.4.1 – v2.5.3 (2026-10-28 — 2026-11-08)**: Universal Multi-Storage Architecture Evolution:
   - **Production Graduation**: Hardened Proxmox VE 8.x and 9.x hypervisor storage integration with bounded `pvestatd` probes and `block-image` Sentinel profiles.
   - **Multi-Platform Interoperability**: Unified storage interoperability across Proxmox VE clusters, TrueNAS, Synology, Windows, macOS, and Podman.
   - **4 MiB BLAKE3 & Atomic Chunk Staging**: Full alignment with the MeshFS pure-BLAKE3 CAS engine for tear-free VM disk and LXC rootfs storage.
   - **Dual-Hub WireGuard Topology Without SPOF**: Cross-node Proxmox VE replication and live migration over redundant encrypted links.
