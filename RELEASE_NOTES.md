# Automata Linux v0.4.0-debug

Workloads use manifest format 17. Console output and system logging are enabled for this image.

## Highlights

- **Confidential GPU & NVIDIA Blackwell support (`gcp-sev` / `g4-standard-48`):** Bundles Linux `7.3.7-automata-v040`, NVIDIA driver `580.196.07` CDI (with PTX JIT compiler, unversioned libraries, and `nvidia-smi`), and Portal NVIDIA SPDM 1.1 GPU attestation (`verify-session --require-gpu`).
- **Option A image storage (`atakit-portal` `49da3ba`):** Drops the fixed 8 GiB `pool.ext4` loopback image store; Podman `graphroot` lives directly on `/atakit-portal/containers` (scaling with `--boot-disk-size`) and `baby-containers.image-store-size-mib` is enforced strictly against retained baby-container images.
- **Reusable cloud disks (`atakit-ng` `305d323`):** Supports explicit existing GCP persistent disk reattachment via `--attach-disk`.

## Archives and verification

Choose `all` for the complete archive, or choose `aws`, `azure`, `gcp` or `qemu` for a single disk format. Each archive has its own signed measurement pack carrying all 6 cloud profiles and 44 machine and firmware variants (`aws-sev-snp`, `azure-sev-snp`, `azure-tdx`, `gcp-sev-snp`, `gcp-tdx`, and `gcp-sev`).

Check `SHA256SUMS` with `sha256sum -c SHA256SUMS`. Verify the pack signature with the trusted publisher public key and match the signed `archive_sha256` to the archive you use.
