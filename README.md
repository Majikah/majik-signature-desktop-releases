# Majik Signature Desktop

**A native desktop workspace for cryptographic signing, verification, identity, and automation — with configurable hybrid and post-quantum signatures.**

<a href="https://majikah.solutions/products/majik-signature">
  <img width="1920" alt="Majik Signature Desktop" src="https://github.com/user-attachments/assets/e2843b67-a04c-4119-9ec2-196d746524b8" />
</a>

Majik Signature Desktop lets you sign text and digital files, verify signatures, manage cryptographic identities, and automate verification workflows. Detached signatures work with any file format; embedded signatures are available for supported formats.

The desktop application combines a React and TypeScript interface, a Tauri 2 and Rust runtime, the Majik Signature SDK, and a local SQLCipher-backed data store. Core signing and verification are designed to run locally, with optional online services kept separate from those core operations.

**Sign it. Share it. Verify it.**

---

## Current release status

**Updated: 23 December 2026**

**Majik Signature Desktop v2.0.0 is published.** The official GitHub Release was published on 20 December 2026 at 19:35 UTC (21 December 2026, 03:35 Philippine Time). It is the latest published release and supersedes v1.3.0.

The published release includes Windows x64 installers and MSIX packages, plus Linux x86_64 packages. Available release assets include the Windows .exe, .msi, and .msix packages; Linux .AppImage, .deb, .rpm, and .tar.gz packages; SHA256SUMS.txt; RELEASE-MANIFEST.json; an SPDX SBOM; an SBOM report; the release changelog; and the signed release map.

- **[Download Majik Signature Desktop v2.0.0](https://github.com/Majikah/majik-signature-desktop-releases/releases/tag/v2.0.0)**
- [Latest published release](https://github.com/Majikah/majik-signature-desktop-releases/releases/latest)
- [All releases and release notes](https://github.com/Majikah/majik-signature-desktop-releases/releases)

Download only from the official release page and verify the downloaded package against the published SHA-256 checksums. The published v2.0.0 release targets Windows x64 and Linux x86_64; macOS is not currently a configured release target.

## What changed in v2.0.0

Version 2.0.0 is a major cryptography, signing, and verification update. It moves the application beyond one fixed signature combination and introduces account-specific signing profiles.

- **Multi-algorithm signing:** choose the signature algorithms used for an operation from the signing keys registered to the active Majik Key account.
- **Five signing profiles:** Hybrid Standard, Hybrid Light, PQ Hybrid Compact, Maximum PQ, and Custom.
- **Expanded post-quantum algorithms:** integrates ML-DSA (NIST FIPS 204) and SLH-DSA (NIST FIPS 205) support alongside Ed25519.
- **Verified account upgrades:** add optional algorithms to an existing account after recovery-phrase and current-passphrase verification, without replacing the account identity.
- **Clearer verification evidence:** signing and verification results identify the algorithms actually used, with readable names and signer-level outcomes.
- **Improved identity verification:** adds a public MUID verification workflow based on server-attested current and historical public signing keys, subject to the service deployment requirements below.
- **Stronger Stamp Studio isolation:** improves account switching, account-lock handling, and cleanup of decrypted stamp previews and cached data.
- **More reliable desktop workflows:** includes improvements to large-file handling, verification, native streaming, and WebDriver/Tauri end-to-end test infrastructure.

### Signing profiles

| Profile | Purpose |
| --- | --- |
| **Hybrid Standard** | Combines Ed25519 and ML-DSA-87. |
| **Hybrid Light** | A lighter hybrid signing profile, subject to the account's registered keys. |
| **PQ Hybrid Compact** | A compact post-quantum hybrid profile, subject to the account's registered keys. |
| **Maximum PQ** | A broader post-quantum profile when the required keys are available. |
| **Custom** | Lets users choose a supported combination of registered signature algorithms. |

Profile availability is account-specific. A profile is only selectable when the active account has the required signing-purpose keys. Custom profiles must include a post-quantum signature component. Key-agreement and key-encapsulation algorithms are not treated as digital-signature algorithms.

Existing accounts can use the **Manage Key Algorithms** workflow to add optional algorithms after the required recovery phrase and passphrase checks. A safe account-specific optional-key removal operation is not currently exposed by the desktop native interface.

---

## Signing and verification

### Sign text and files

Majik Signature supports cryptographic signing for text and digital files.

- **Detached signatures:** create a portable `.mjksig` signature envelope for any file format, including unknown and proprietary formats. The original file bytes remain untouched.
- **Embedded signatures:** embed signature information in supported formats while preserving the format's normal use.
- **Multiple signers:** support independent signatures, signer status, signing history, and expected signing order.
- **Expiration:** include an optional validity period and inspect whether a signature has expired.
- **Revision chains:** verify relationships between revisions and inspect the associated signatures and signing history.
- **Sealing and integrity:** inspect the seal, digest, policy, and other available verification evidence.

A cryptographically valid signature proves that the signed data verifies against a public key. It does not, by itself, establish the real-world identity, authority, intent, or legal status of the person associated with that key. Use a trusted account, contact, or attested public identity when making signer-trust decisions.

### MJKS Maps and batch workflows

A `.mjksmap` Signature Map provides a structured manifest for supported multi-file and folder workflows. It can be used to organize files and signatures, support batch signing and verification, and retain signer and revision information for the mapped set.

Supported archive workflows can package and inspect manifest-based file sets. Archive intake, extraction, and repacking are bounded; they should not be treated as unrestricted archive processing.

### Backward compatibility

New signing workflows use the current signature format. The application retains protocol-aware verification support for previously created, supported signature artifacts. A failed verification under the current format is not silently reinterpreted as a different format.

---

## Stamp Studio

Stamp Studio creates visual or audio marks that can be applied to supported content before the resulting file is signed. Stamping is a content-editing operation; it is separate from the cryptographic signature.

Current supported workflows include:

- Visual stamping for supported PDF, DOCX, XLSX, and raster-image workflows.
- Layered audio stamps with track and master processing, preview, and rendering through the bundled FFmpeg sidecar.

Supported formats and limits depend on the specific workflow. Video, TIFF/TIF, HEIC, and HEIF stamping are not claimed as supported capabilities.

---

## Identity and key management

Majik Signature uses Majik Key accounts to manage cryptographic identities and signing keys.

- Create or import an account and manage its registered key inventory.
- Resolve signing profiles from the active account's available signature keys.
- Add optional algorithms to an existing account through the verified upgrade flow.
- Maintain local contacts and contact groups for signer selection and verification.
- Review signer-level evidence and distinguish cryptographic validity from independently established identity trust.

The account inventory can include keys for different cryptographic purposes. For example, X25519 and ML-KEM-768 are used for key agreement or key encapsulation, while Ed25519, ML-DSA, and SLH-DSA are signature algorithms. The application keeps those purposes distinct in signing-profile selection.

---

## Automation, scanning, and integrations

### Hot Folders

Hot Folders watch configured locations and automatically verify incoming files. They can route results into **Passed** or **Failed** destinations for review or downstream processing.

**The currently supported Hot Folder mode is verification. Native unattended Hot Folder signing is not wired.**

### Command-line interface

The local `mjksig` CLI supports developer and operational automation for supported signing, verification, sealing, and related workflows. It can be used from scripts and local release or CI workflows.

### Model Context Protocol (MCP)

The local `mjksig-mcp` server exposes supported Majik Signature operations to MCP-compatible assistants and tools. It is designed to work with the desktop runtime and its approval boundaries; it is not a remote service that receives or exports private keys.

See the [Majik Signature CLI and MCP documentation](https://majikah.solutions/products/majik-signature/docs/mjksig-cli-mcp).

### File identification and scanning

The application includes file-identification and rule-scanning workflows for supported inputs. Processing limits and configured scanning rules still apply.

---

## Desktop architecture and data protection

Majik Signature Desktop uses a native Tauri 2 and Rust runtime with a React/TypeScript interface.

- **Local cryptographic operations:** core signing and local verification run through the desktop runtime.
- **Local private-key handling:** private-key material is intended to remain under the user's control on the device.
- **Encrypted local persistence:** application data uses a SQLCipher-configured SQLite store.
- **Platform credential integration:** Windows uses Windows Hello and Windows Credential Manager integration; Linux uses the freedesktop Secret Service API where available.
- **Offline-capable core:** core local signing and verification do not require an internet connection.
- **Optional network services:** online identity, MUID registry lookups, SignRoom, timestamp requests, and update checks require their corresponding services and a network connection.

Credential-store behavior is platform-dependent. Windows Hello and Linux Secret Service do not provide identical interaction or unlock guarantees.

---

## Service-dependent features and current boundaries

Some application workflows depend on a separately deployed service or have specific scope limits. The source repository maintains the detailed [2.0.0 pre-release checklist](https://github.com/Majikah/majik-signature-desktop/blob/main/docs/release/2.0.0-pre-release-checklist.md).

| Area | Current status and boundary |
| --- | --- |
| **Trusted timestamps** | The configured timestamp service currently returns a legacy-compatible token. Issuance and attachment for the current hybrid signature format, including independent trust of the timestamp signer, require the matching service and client contract. Do not assume current-format hybrid timestamp support is deployed. |
| **SignRoom** | The desktop includes collaboration workflows for sessions, drafts, participants, invitations, files, signing evidence, and audit history. Creating sessions with the current hybrid-signature workflow remains gated until the target Worker/API deployment and end-to-end service contract are verified. |
| **Public MUID verification** | Depends on the server-attested public-key registry, its database migration, and Worker deployment. The current workflow verifies one selected file at a time, is buffered, and has a 1 GiB input ceiling; batch and MJKSMAP public-identity verification are not included. |
| **MJKKEY imports** | Mnemonic-based account creation and import are separate from encrypted-container byte import. Complete optional-key inventory preservation for byte-based MJKKEY imports requires a published and verified matching client/native contract. |
| **Hot Folders** | Automated verification is supported; native unattended signing is not wired. |
| **Platform packaging** | A platform being configured or having a source build does not replace installer, upgrade, file-association, credential-store, updater, and clean-machine smoke tests for the actual packaged release. |

These boundaries are intentional. The presence of a workflow in the source tree does not, by itself, mean that every external service or production deployment has been enabled and validated.

---

## Download

Download Majik Signature Desktop only from the official [GitHub Releases](https://github.com/Majikah/majik-signature-desktop-releases/releases) page.

### Release platforms

| Platform | Current release target |
| --- | --- |
| **Windows** | x64 |
| **Linux** | x86_64 |
| **macOS** | Not currently configured as a release target |

Package formats vary by release. Published releases may provide Windows installers and Linux packages such as `.deb`, `.rpm`, or `.tar.gz`. Check the assets attached to the specific published version rather than assuming every format is available in every release.

For releases that provide them, use `SHA256SUMS.txt` to verify downloaded assets and review the release manifest and SBOM. Download only from a published release in the official repository.

---

## Free core signing and verification

Core local signing and verification are free to use. Optional online services and service-dependent workflows may have separate availability, account, or usage requirements. Consult the [official product page](https://majikah.solutions/products/majik-signature) for current product and service information.

---

## Official links

| Resource | Link |
| --- | --- |
| Product page | [Majik Signature](https://majikah.solutions/products/majik-signature) |
| Downloads | [GitHub Releases](https://github.com/Majikah/majik-signature-desktop-releases/releases) |
| Product documentation | [Majik Signature Documentation](https://majikah.solutions/products/majik-signature/docs) |
| Desktop source repository | [majik-signature-desktop](https://github.com/Majikah/majik-signature-desktop) |
| `.mjksig` specification | [MJKSIG Specification](https://github.com/Majikah/majik-signature/blob/main/MJKSIG_SPEC.md) |
| `.mjksmap` specification | [MJKSMAP Specification](https://github.com/Majikah/majik-signature/blob/main/MJKSMAP_SPEC.md) |
| `.mjksig` media type | [IANA registration](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksig) |
| `.mjksmap` media type | [IANA registration](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksmap) |
| Security policy | [SECURITY.md](SECURITY.md) |
| Majikah | [majikah.solutions](https://majikah.solutions) |

---

## Security and responsible use

Always obtain installers from the official release repository. Review the release notes and verify checksums where supplied.

Never share recovery phrases, passphrases, private keys, authentication tokens, or decrypted backup files in public issues, screenshots, logs, or support requests.

Digital signatures provide cryptographic evidence about data and keys; they do not automatically provide legal notarization or establish a signer's legal identity, authority, intent, or the enforceability of a document.

For suspected security vulnerabilities, follow the [private reporting guidance in SECURITY.md](SECURITY.md) rather than publishing exploit details in a public issue.

---

© 2026 Majikah Solutions OPC. All rights reserved.
