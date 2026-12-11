# Automata Linux v0.4.1-debug

Workloads use manifest format 17. Console output and system logging are enabled for this image.

## Highlights

- **Post-quantum TLS 1.3 & format-3 EKM channel binding (`atakit-portal` `3c51cba`, `atakit-ng` `c4a1e63`):** Enforces TLS 1.3 `X25519MLKEM768` and binds `/tls-attestation` format 3 to the connection's TLS Exported Keying Material (EKM).
- **Podman 6.2.1 container runtime & `pasta` networking:** Upgrades the in-CVM container stack to Podman `6.2.1`, Netavark `2.1.0`, Aardvark-DNS `2.1.0`, and rootless `pasta` with synthetic IPv4 subnet (`198.19.255.2/30`) for internal-IP parity.
- **Read-only guest UDS `GET /manifest` (`atakit-portal` `3c51cba`):** Exposes the exact canonical measured workload manifest bytes read-only over the guest Portal Unix socket (single-read supervisor binding freeze, zero TOCTOU, zero unmeasured secrets).
- **Portal ingress & upload hardening:** Adds ALPN preface timeout, per-peer-IP connection cap (64/256), per-response HTTP/2 stall deadline (60s), two-tier idle timeout (30s/300s), bounded PAX/tar headers, and streaming baby-container upload limits.
- **Atakit CLI `v0.8.1` (`c4a1e63`):** Adds AMD KDS VCEK caching with jittered 429 retry/backoff, `--passphrase-file` / `--passphrase-fd` disk unlock with strict PCR23 & signed workload trust-pack policy enforcement, `--no-chain` / `chain = ""` target overrides, `atakit trust-pack fetch-roots`, and strict canonical hash-ordering for `workload-spec.json`.

## Archives and verification

Choose `all` for the complete archive, or choose `aws`, `azure`, `gcp` or `qemu` for a single disk format. Each archive has its own signed measurement pack carrying all 6 cloud profiles and 44 machine and firmware variants (`aws-sev-snp`, `azure-sev-snp`, `azure-tdx`, `gcp-sev-snp`, `gcp-tdx`, and `gcp-sev`).

Check `SHA256SUMS` with `sha256sum -c SHA256SUMS`. Verify the pack signature with the trusted publisher public key and match the signed `archive_sha256` to the archive you use.
