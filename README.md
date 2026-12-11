# Automata Linux v0.4.1-debug

The debug image enables console logging and serial root access. Anyone with console access can read workload data and secrets. Use this image for debugging. Hardware attestation still requires hardware debug mode to be disabled. Workloads require manifest format 17. Use atakit CLI v0.8.1 (`c4a1e63`) or newer.

```sh
atakit image pull automata-linux:v0.4.1-debug
```

## Supported machines

| Signed platform profile | Machine types |
|---|---|
| `aws-sev-snp` | `c6a.12xlarge`, `c6a.16xlarge`, `c6a.2xlarge`, `c6a.4xlarge`, `c6a.8xlarge`, `c6a.large`, `c6a.xlarge`, `m6a.2xlarge`, `m6a.4xlarge`, `m6a.8xlarge`, `m6a.large`, `m6a.xlarge` |
| `azure-sev-snp` | `Standard_DC2as_v5`, `Standard_DC8ads_v5`, `Standard_DC8ads_v6` |
| `azure-tdx` | `Standard_DC16eds_v6`, `Standard_DC2es_v6`, `Standard_DC4eds_v6` |
| `gcp-sev` | `g4-standard-48` |
| `gcp-sev-snp` | `n2d-standard-4` |
| `gcp-tdx` | `c3-standard-176`, `c3-standard-176-lssd`, `c3-standard-22`, `c3-standard-22-lssd`, `c3-standard-4`, `c3-standard-4-lssd`, `c3-standard-44`, `c3-standard-44-lssd`, `c3-standard-8`, `c3-standard-8-lssd`, `c3-standard-88`, `c3-standard-88-lssd`, `c4-standard-144`, `c4-standard-16`, `c4-standard-192`, `c4-standard-2`, `c4-standard-24`, `c4-standard-32`, `c4-standard-4`, `c4-standard-48`, `c4-standard-8`, `c4-standard-96` |

The signed measurement packs cover six profiles and 44 machine and firmware variants (`gcp-sev` adds NVIDIA RTX PRO 6000 Blackwell on `g4-standard-48`). Availability depends on provider region, quota and capacity. Each VM must satisfy the signed measurements and security attributes for its profile. The QEMU archive is for local development.

## Verify the downloads

Download the 23 release files into an empty directory. Verify the signed Git tag with a Git signing identity you trust. Run the verifier from that checkout. Supply the publisher public key from an independently trusted source.

```sh
cd /path/to/downloads
sha256sum --check SHA256SUMS
python3 /path/to/checkout/scripts/verify-release.py . \
  --publisher-key "$PUBLISHER_PUBLIC_KEY" --scratch-dir /path/to/private-scratch
```

The verifier checks the archive hashes, signatures and release metadata. Before sending secrets to a running workload, verify its fresh hardware evidence and check the signed workload and image policies against trusted measurements. The VM itself cannot establish which publisher key to trust.

## Runtime settings

Container images use Podman 6.2.1 with rootless `pasta` networking and Option A storage directly on `/atakit-portal/containers` (scaling with `--boot-disk-size`), while `baby-containers.image-store-size-mib` bounds retained baby-container images. Portal serves TLS 1.3 `X25519MLKEM768` with format-3 EKM channel binding and exposes the measured workload manifest read-only over the guest Unix socket (`GET /manifest`). CPU placement selects guest CPUs. Idle and frequency controls depend on what the provider exposes. The default and maximum open-file limit are 1,048,576.

The release tag identifies this documentation. The image sources are private. Provenance records the original build revisions, binary hashes, and which measurements were directly observed or inferred. Build timestamps normalized to the Unix epoch support reproducibility.

[Release notes](RELEASE_NOTES.md) · [Provenance](provenance.json)
