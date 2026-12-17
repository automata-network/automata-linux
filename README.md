# Automata Linux v0.4.2-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.2**. Rebuild workloads with `format = 18` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 18 on initial startup and after reboot. It rejects format 17 archives.


```sh
atakit image pull automata-linux:v0.4.2-debug
```

The base image ID is `0x79e39c597abdfc68d9c7b9dd267148f804ba816dad7f7e5d63fe8f2c3775cb41`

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

## Automatic registration

Portal starts the owner authorization window immediately before signing,
after it generates the proofs. The default window remains 300 seconds.
For caller-authorized operations, Portal keeps the original deadline.
The workload's `sessionTtl` still controls the registered session lifetime.

Use revision 4 of the measurement pack for this archive.
AWS SEV-SNP verification requires both SHA-256 and SHA-384.

## Workload changes

- Set `shm-size` on the main container, a dependency or a baby container
  slot. Each container has a private `/dev/shm` with a default limit of
  `64MB`. Use whole numbers from `1MB` to `128GB` in binary units.
  For example, `shm-size = "1GB"` allows up to 1 GiB. This limit reserves
  no memory. Size the VM for simultaneous use across containers.
- Declare temporary directories under `[shared-dirs.<name>]` and grant
  access to specific services. A parent can share a Unix socket with
  a dependency and keep it private from baby containers.
- Set `network` per baby container slot. The default `parent` shares the
  selected parent service's network. Use `none` for loopback only or
  `workload` for a separate address and DNS name on the workload network.
  A shared socket can still carry traffic with `network = "none"`.

Both workload measurements cover these settings. They do not cover
runtime directory contents or socket traffic.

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
