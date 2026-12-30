# Automata Linux v0.4.4-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.5**. Rebuild workloads with `format = 20` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 20 on initial startup, during updates, and after reboot. It rejects
format 19 and earlier archives.

```sh
atakit image pull automata-linux:v0.4.4-debug
```

The base image ID is `0x62be0e7adb9709ebdcb7dbdae040b50935780f9e2d70322ff789661e08d41f21`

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

## Format 20 and workload changes

- **Format 20 ONLY admission**: Portal requires `format = 20` in
  `atakit-workload.toml` and rejects `format = 19` and older archives.
- **Baby-owner protected storage & persistent writable baby rootfs**:
  Operator baby containers can declare LUKS2-encrypted persistent writable
  root filesystems and data volumes backed by either a file-backed
  `role = "baby-pool"` disk, a dedicated raw `role = "baby-raw"` disk,
  or Portal-managed `@portal` workload-owner storage.
- **TPM-sealed `PolicyOR` handover & signed baby-owner grants**:
  Baby-owner-owned slots (`owner = "baby-owner"`) require ES256K-signed
  launch, replace, retire, and `v1 -> v2` workload-upgrade handover grants
  (`atakit baby-owner grant`, `atakit baby-owner approve-handover`,
  `--baby-approval`, and single-owner `--approve-babies`), preserving
  writable baby rootfs packages and protected data across cold workload
  upgrades, automatic rollback, 2-of-3 recovery publisher rotation, and
  host reboots while preventing unauthorized workload-to-baby data access.
- **Atomic baby image replacement & attestation**: `/baby-container/replace-instance`
  atomically swaps a baby container's image while wiping rootfs state and
  preserving `protected-storage` volumes; `atakit baby-owner attest`
  cryptographically attests running baby instances and their storage state.
- **Inherited Format 19 capabilities**: In-place cold workload updates
  with Mode A graceful drain/confirm/rollback, 2-of-3 `[recovery]`
  publisher key rotation, TPM 2.0 NV monotonic counters (`[counters.<name>]`),
  and measured `memory`, `pids-limit`, and `stop-timeout` budgets.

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
