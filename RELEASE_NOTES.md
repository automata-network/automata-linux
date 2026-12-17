# Automata Linux v0.4.2-debug

**Use this image only for debugging.** It enables serial output, Portal diagnostics and a root shell. Anyone with console access can read workload data and secrets. Keep production secrets off this image.
The signed cloud policies require hardware debug mode to be disabled.

Use Atakit CLI **v0.8.2**. Rebuild workloads with `format = 18` in
`atakit-workload.toml` and update their trusted measurements. Portal requires
format 18 on initial startup and after reboot. It rejects format 17 archives.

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

## Companion tools

Atakit CLI v0.8.2 accepts signed trust packs for cloud verification and
unmeasured data updates. Azure image uploads share one storage account
per subscription and region. Each image reference has its own disk path.
Removing a gallery version retains its uploaded disk and may incur storage charges.

Workloads can use verifierd v0.1.0 as a separate dependency. Each request
supplies a live Portal target or a session bundle and selects chain verification
or signed trust packs. The API uses JSON with unpadded base64url for binary data.

## Archives and verification

Choose `all` for all disk formats, or use `aws`, `azure`, `gcp` or `qemu`
for a single format. QEMU is for local development. Each archive has its own
signed measurement pack covering six cloud profiles and 44 machine and
firmware variants. Check the selected variant against the signed policy.

Check `SHA256SUMS` with `sha256sum --check SHA256SUMS`. Run
`scripts/verify-release.py` from the matching signed documentation tag
with an independently trusted publisher public key. Verify fresh hardware
evidence and the workload policy before sharing sensitive data.
