# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in PureAuth, please report it privately using GitHub’s Private Vulnerability Reporting system.

To submit a security vulnerability report:

1. Navigate to the PureAuth GitHub repository.
2. Open the Issues tab.
3. Click New issue.
4. Select Report a security vulnerability.
5. Complete all required fields and provide as much relevant information as possible.
6. Click Submit report.

Your report should include:

* A detailed description of the vulnerability.
* The affected version(s) of PureAuth.
* Steps to reproduce the vulnerability.
* A proof of concept (if available).
* The potential security impact.

> [!IMPORTANT]
> Do not report security vulnerabilities through public GitHub Issues or other public channels. Please keep vulnerability details confidential until the issue has been resolved and public disclosure has been coordinated with SzymeX Dev Studio.

All submitted security reports will be reviewed by the project maintainers.

## Security Patch and Disclosure Policy

### Security Patch Distribution

When a security vulnerability is reported and confirmed in a supported version of PureAuth, a dedicated security patch will be released exclusively for the affected supported version identified in the vulnerability report, where applicable.

- Dedicated security patches are provided only for versions listed as supported in this security policy.
- Other previously released versions will not automatically receive dedicated security patches, even if they are listed as supported.
- The security fix will also be incorporated into the next applicable release of the latest PureAuth version as part of the standard update process.
- If the reported version is already the latest release, the security fix will be distributed through a standard update rather than a dedicated security patch.
- Unsupported versions are not eligible for dedicated security patches.
- Administrators using affected versions that do not receive a dedicated security patch are strongly encouraged to upgrade to a patched version.

### Security Patch Versioning

Dedicated security patches use a four-component versioning format:

`MAJOR.MINOR.PATCH.SECURITY`

The fourth component represents the security patch revision for a specific version.

For example, if a vulnerability is reported in PureAuth 6.3.2:

- `6.3.2.1` — First dedicated security patch for version 6.3.2.
- `6.3.2.2` — Second dedicated security patch for version 6.3.2.
- `7.0.1` — Standard update incorporating the security fix, assuming 7.0.0 is the latest release.

Intermediate versions, such as 6.4.0 and 6.4.1, will not automatically receive dedicated security patches.

### Distribution Channels

Dedicated security patches for older supported versions are distributed exclusively through the official PureAuth GitHub repository.

All dedicated security patches are available in the [Security Patches](./security-patches) directory, accessible through the Code section of the repository.

Each dedicated security patch will be associated with a corresponding version tag.

The Security Patches directory provides information about available security patches, their corresponding base versions, associated security advisories, and download links.

Dedicated security patches will not be published through GitHub Releases or Modrinth.

GitHub Releases and Modrinth will continue to receive standard PureAuth releases, including updates to the latest version that incorporate security fixes.

### Security Patch Announcements

Announcements regarding the availability of dedicated security patches will be published through the Announcements category in GitHub Discussions.

Each announcement will include:

- The affected version for which the dedicated security patch is provided.
- The security patch version.
- A download link to the corresponding security patch.
- The associated security advisory identifier, where applicable.

During the private disclosure period, announcements will not reveal technical details of the vulnerability.

Server administrators are encouraged to monitor official PureAuth announcements and install applicable security updates as soon as possible.

### Coordinated Vulnerability Disclosure

All confirmed security vulnerability reports will remain private until all required updates addressing the reported vulnerability have been publicly released and the subsequent disclosure period has elapsed.

Required updates include:

- The dedicated security patch for the reported supported version, where applicable.
- The next applicable standard release of the latest PureAuth version incorporating the security fix, where applicable.

Once all required updates have been publicly released, a 48-hour disclosure period will begin.

The associated GitHub Security Advisory will be made public after this 48-hour period has elapsed.

The purpose of this period is to provide server administrators with additional time to update their installations before technical details of the vulnerability become publicly available.

If any required update has not yet been released, the security advisory will remain private and the 48-hour disclosure period will not begin.

### Security Advisory Publication

Once the coordinated disclosure process has been completed, the published security advisory will provide relevant information about the vulnerability, including:

- Affected versions.
- Patched versions.
- Affected components.
- Technical details and security impact.
- Available security patches and corresponding download links.

During the private disclosure period, security patch announcements and standard release notes may reference the associated security advisory identifier without revealing technical details of the vulnerability.

Reporters must not publicly disclose the vulnerability before the official disclosure date unless explicit authorization has been granted by the PureAuth maintainers.

## Supported Versions

Supported versions of the PureAuth plugin are listed in the table below. 
Supported versions will receive security updates.

| Version | Supported          |
| ------- | ------------------ |
| 7.0.0   |         ✅         |
| 6.4.1   |         ❌         |
| 6.4.0   |         ❌         |
| 6.3.2   |         ❌         |
| 6.3.1   |         ❌         |
| 6.3.0   |         ❌         |
| 6.2.0   |         ❌         |
| 6.1.0   |         ❌         |
| 6.0.0   |         ❌         |
| 5.4.1b  |         ❌         |
| 5.4.0b  |         ❌         |
| 5.3.8   |         ❌         |
| 5.3.7   |         ❌         |
| 5.3.6   |         ❌         |
| 5.2.4   |         ❌         |
| 5.1.3   |         ❌         |
| 5.0.3   |         ❌         |
| 5.0.2   |         ❌         |
| 5.0.2b  |         ❌         |
| 4.0.3   |         ❌         |
| 4.0.2   |         ❌         |
| 4.0.0   |         ❌         |
| 3.4.0   |         ❌         |
| 3.2.0   |         ❌         |
| 2.7.0   |         ❌         |
| 2.6.0b  |         ❌         |
| 1.4.0   |         ❌         |
| 1.3.0   |         ❌         |
| 1.2.0b  |         ❌         |
| 1.1.0a  |         ❌         |
| 1.0.0a  |         ❌         |
