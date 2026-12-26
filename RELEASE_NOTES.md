# Automata Linux v0.4.3-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.4**. Rebuild workloads with `format = 19` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 19 on initial startup and after reboot. It rejects format 18 archives.

## Format 19 workload features

- **In-place cold workload updates (`v1 -> v2`)**: Signed upgrade tickets,
  Mode A workload-controlled drain and reboot (`/update/ready`) with probation
  confirmation (`/update/confirm`), automatic rollback on confirm timeout, and
  `PolicyOR` TPM-sealed `[disks]` handover. Works with `rootfs = "read-only"`
  operator baby containers under `rootfs-encryption = "tpm-integrity"`;
  `rootfs = "writable"` encrypted baby-root handover is rejected in this release.
- **2-of-3 recovery publisher rotation**: Measured `[recovery]` quorum policy
  supporting emergency publisher key rotation while preserving encrypted disks
  and TPM NV counters, plus rolling-recovery peer attestation via signed
  `endorsement.json` bundles.
- **TPM 2.0 NV monotonic counters**: Measured `[counters.<name>]` declarations
  with writer allowlists, compare-and-swap increments over the Portal Unix
  socket, and automatic write-gating during update probation.
- **Container resource limits and graceful stop budgets**: Measured `memory`,
  `pids-limit`, and `stop-timeout` settings for the main service, dependencies,
  and baby-container slots.

Use revision 1 of the measurement pack for this archive.
AWS SEV-SNP verification requires both SHA-256 and SHA-384.

## Companion tools

- **Atakit CLI v0.8.4** adds Format 19 workload builds, external signer support
  (`--sign-command` with X.509 SPKI PEM public keys and ASN.1 DER signatures),
  in-place workload update commands (`atakit upgrade-ticket`, `atakit cloud workload
  update`), and unified recovery signing (`atakit workload recovery sign`).
- **`atakit-verifierd` v0.2.0** (`ghcr.io/automata-network/atakit-verifierd@sha256:b17ddd1254d8798502a430018f98df1de5ec50ca1bfaa59d4f5af320577a6eff`) adds Format 19 trust-pack verification, rolling-recovery
  `publisher_endorsement` peer attestation, and configurable AMD KDS mirror
  support (`VERIFIERD_AMD_KDS_URL` / `amd-kds-url`).

## Archives and verification

Choose `all` for all disk formats, or use `aws`, `azure`, `gcp` or `qemu`
for a single format. QEMU is for local development. Each archive has its own
signed measurement pack covering six cloud profiles and 44 machine and
firmware variants. Check the selected variant against the signed policy.

Check `SHA256SUMS` with `sha256sum --check SHA256SUMS`. Run
`scripts/verify-release.py` from the matching signed documentation tag
with an independently trusted publisher public key. Verify fresh hardware
evidence and the workload policy before sharing sensitive data.
