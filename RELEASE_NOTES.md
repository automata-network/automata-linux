# Automata Linux v0.4.4-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.5**. Rebuild workloads with `format = 20` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 20 on initial startup, during updates, and after reboot. It rejects
format 19 and earlier archives.

## Format 20 workload features

- **Format 20 ONLY admission**: Portal enforces `format = 20` on `/init`,
  update staging, and reboot recovery, returning `400 format_unsupported`
  for Format 19 and older archives.
- **Persistent writable baby rootfs & protected storage**: Baby-container
  slots can configure `rootfs = "writable"` (`persistent`, `session`, or
  `ephemeral`) and `protected-storage` LUKS2 volumes backed by
  `role = "baby-pool"` files, dedicated `role = "baby-raw"` disks, or
  `@portal` workload-owner storage, with `MS_NOEXEC` on data vaults.
- **Mutual-distrust baby-owner handover (`v1 -> v2`)**: Slots with
  `owner = "baby-owner"` bind TPM-sealed LUKS2 keys to a `PolicyOR`
  session authorized by ES256K baby-owner grants (`launch`, `replace`,
  `retire`, and `approve-handover`), preserving persistent baby rootfs
  packages and protected volumes across workload upgrades, rollbacks,
  2-of-3 recovery publisher rotations, and cold reboots.
- **Atomic baby image replacement & attestation**: Supports
  `/baby-container/replace-instance` (fresh rootfs, retained protected
  volumes), `on-workload-start` automatic restart policy, and
  `atakit baby-owner attest`.
- **Dedicated controller network isolation**: Workloads can pair baby
  slots (`network = "parent"`) with a dedicated `nftables` controller
  container enforcing default-drop baby egress while allowing other
  workload services normal network access.

Use revision 1 of the measurement pack for this archive.
AWS SEV-SNP verification requires both SHA-256 and SHA-384.

## Companion tools

- **Atakit CLI v0.8.5** adds Format 20 workload builds and validation,
  `atakit baby-owner` (`grant launch|replace|retire`, `approve-handover`,
  `attest`), unified upgrade activation (`--baby-approval` and
  `--approve-babies`), and preflight verification of protected volumes.
- **`atakit-verifierd` v0.2.0** (`ghcr.io/automata-network/atakit-verifierd@sha256:b17ddd1254d8798502a430018f98df1de5ec50ca1bfaa59d4f5af320577a6eff`) supports off-chain trust-pack verification and
  rolling-recovery `publisher_endorsement` peer attestation.

## Archives and verification

Choose `all` for all disk formats, or use `aws`, `azure`, `gcp` or `qemu`
for a single format. QEMU is for local development. Each archive has its own
signed measurement pack covering six cloud profiles and 44 machine and
firmware variants. Check the selected variant against the signed policy.

Check `SHA256SUMS` with `sha256sum --check SHA256SUMS`. Run
`scripts/verify-release.py` from the matching signed documentation tag
with an independently trusted publisher public key. Verify fresh hardware
evidence and the workload policy before sharing sensitive data.
