# Automata Linux v0.4.3-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.4**. Rebuild workloads with `format = 19` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 19 on initial startup and after reboot. It rejects format 18 archives.

```sh
atakit image pull automata-linux:v0.4.3-debug
```

The base image ID is `0xd3316cdeabba64c0c5eca0dcd4e5b9a1ff3b35797ebc8efe7663b7243080412b`

## Supported machines

| Signed platform profile | Machine types |
|---|---|
| `aws-sev-snp` | `c6a.12xlarge`, `c6a.16xlarge`, `c6a.2xlarge`, `c6a.4xlarge`, `c6a.8xlarge`, `c6a.large`, `c6a.xlarge`, `m6a.2xlarge`, `m6a.4xlarge`, `m6a.8xlarge`, `m6a.large`, `m6a.xlarge` |
| `azure-sev-snp` | `Standard_DC2as_v5`, `Standard_DC8ads_v5`, `Standard_DC8ads_v6` |
| `azure-tdx` | `Standard_DC16eds_v6`, `Standard_DC2es_v6`, `Standard_DC4eds_v6` |
| `gcp-sev` | `g4-standard-48` |
| `gcp-sev-snp` | `n2d-standard-4` |
| `gcp-tdx` | `c3-standard-176`, `c3-standard-176-lssd`, `c3-standard-22`, `c3-standard-22-lssd`, `c3-standard-4`, `c3-standard-4-lssd`, `c3-standard-44`, `c3-standard-44-lssd`, `c3-standard-8`, `c3-standard-8-lssd`, `c3-standard-88`, `c3-standard-88-lssd`, `c4-standard-144`, `c4-standard-16`, `c4-standard-192`, `c4-standard-2`, `c4-standard-24`, `c4-standard-32`, `c4-standard-4`, `c4-standard-48`, `c4-standard-8`, `c4-standard-96` |

The signed packs cover 44 machine and firmware variants across six profiles.
Provider region, quota and capacity affect availability. The GCP G4 profile
covers the NVIDIA RTX PRO 6000 Blackwell. Use QEMU for local development.

## Verify the downloads

Download all 23 files into an empty directory. Verify the matching signed Git
tag with a signing identity you trust. From that checkout, run the following
commands with an independently trusted publisher public key and a private
scratch directory.

```sh
(cd "$DOWNLOADS" && sha256sum --check SHA256SUMS)
python3 scripts/verify-release.py "$DOWNLOADS" --publisher-key "$PUBLISHER_PUBLIC_KEY" --scratch-dir "$SCRATCH_DIR"
```

The verifier checks the inventory, archive hashes, signatures and release
metadata. The trusted key must come from an independent source. Verify the
running VM's fresh evidence and the signed workload and image policies
before sharing sensitive data.

## Format 19 and workload changes

- **In-place cold workload updates (`v1 -> v2`)**: Stage signed upgrade tickets,
  coordinate graceful shutdown via Mode A (`/update/ready` + `/update/confirm`),
  preserve TPM-sealed `[disks]` across reboot via `PolicyOR` handover, and
  automatically roll back to the last confirmed generation if confirmation times
  out. Supported with `rootfs = "read-only"` operator baby containers under
  `rootfs-encryption = "tpm-integrity"` (`rootfs = "writable"` encrypted baby
  roots are rejected during staging).
- **2-of-3 recovery publisher key rotation**: Workloads can declare a measured
  `[recovery]` quorum policy to authorize publisher key rotation via signed
  recovery upgrade tickets and rolling-recovery peer endorsements
  (`endorsement.json`), preserving encrypted disks and TPM NV counters across
  publisher changes.
- **TPM 2.0 NV monotonic counters (`[counters.<name>]`)**: Named workload
  counters backed by a single hardware TPM NV counter (`0x01400010`) with
  per-counter writer allowlists, compare-and-swap increments, and probation
  write-gating (`HTTP 409 update_in_progress`) until an update is confirmed.
- **Per-service resource limits & shutdown budgets**: Measured `memory`,
  `pids-limit`, and `stop-timeout` settings on the main container, dependencies,
  and baby-container slots.

Use revision 1 of the measurement pack for this archive.
AWS SEV-SNP verification requires both SHA-256 and SHA-384.

## Runtime settings

Portal runs Podman 6.2.1 with rootless `pasta` networking. The boot disk holds
container storage under `/atakit-portal/containers`. The default and maximum
open-file limit is 1,048,576. Portal exposes the measured manifest through
`GET /manifest` on its Unix socket. TLS 1.3 uses `X25519MLKEM768` and binds
the format 3 attestation to the current TLS connection.

The release tag identifies this documentation. The image sources are private.
The build record lists the source revisions, binary hashes, archive contents
and the method used to derive the measurement policy.

[Release notes](RELEASE_NOTES.md) · [Build record](provenance.json)
