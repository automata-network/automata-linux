# Automata Linux v0.3.9-debug

Workloads use manifest format 16. Console output and system logging are enabled for this image.

## Attestation

Portal requests a fresh AWS NitroTPM document or Microsoft Azure Attestation token for each session challenge. Refreshing this evidence preserves the session ID. After an explicit AWS session key rotation, peers can verify fresh evidence against the successor session.

The workload attribute `atakit.attestation.v1.tee.platform-profiles.allowed` selects the allowed platforms. An omitted or empty list normalizes to the same five entries as the explicit default: `aws-sev-snp`, `azure-sev-snp`, `azure-tdx`, `gcp-sev-snp` and `gcp-tdx`. A workload can declare a narrower list. Portal and the verifier check the signed platform attribute. A workload can also require a minimum AMD security version. A machine whose boot measurements match can still fall below that minimum.

## Archives and verification

Choose `all` for the complete archive, or choose `aws`, `azure`, `gcp` or `qemu` for a single disk format. Initramfs entries are sorted during the build for reproducible archive bytes. Each archive has its own signed measurement pack. All five packs carry this image's five cloud profiles and 43 machine and firmware variants. Provenance lists the variants checked on live hardware and those inferred from the same measurement policy.

Check `SHA256SUMS` with `sha256sum -c SHA256SUMS`. Verify the pack signature with an independently trusted publisher public key, and match the signed archive SHA-256 to the file you will use.

Use Atakit CLI v0.7.9 to build and inspect workload trust packs that use the platform allowlist. The published v0.7.8 binary rejects this attribute as unknown. The Linux amd64 v0.7.9 CLI imported all five archives for this image and verified a workload trust pack built from each signed measurement pack. See `verification_cli` in `release-provenance.json` for the tested binary’s SHA-256 and source.
