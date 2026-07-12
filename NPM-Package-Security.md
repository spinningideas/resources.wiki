# NPM Security and Dependency Management Summary

### 1. Supply Chain Attack Patterns and Recent Threats

The npm ecosystem has transitioned from "freak accidents" to a baseline of persistent risk, marked by increasingly sophisticated attacks. Primary attack vectors include:

- **Account Hijacking:** Attackers compromise maintainer credentials to publish poisoned versions of legitimate, high-traffic packages. A notable 2026 incident involved **Axios**, where the lead maintainer was compromised despite using 2FA, leading to the manual publication of version 1.14.1 with a malicious "phantom" dependency.
- **Supply Chain Worms:** Self-replicating worms like **Shai-Hulud** automate credential theft. The May 2026 "mini" variant of this worm hits a developer’s machine, harvests GitHub and npm tokens, and uses them to infect every package that developer has permission to publish.
- **Destructive Payloads:** Modern malware often includes a **"dead man's switch."** If the worm detects that its stolen credentials have been revoked, it executes a `rm -rf` command on the user's home directory, destroying files and forensic evidence.
- **Dependency Confusion & Typosquatting:** Attackers exploit the way npm resolves names by publishing public packages that mimic internal private names or popular public ones (e.g., `axois` instead of `axios`).
- **Slopsquatting:** A new vector where attackers monitor **AI-generated code hallucinations** and publish malicious packages under the non-existent names suggested by tools like ChatGPT or GitHub Copilot.

### 2. Dependency Management and Deterministic Builds

Securing the consumption side of the supply chain requires moving away from implicit trust in "latest" versions.

- **SemVer Risks:** The **caret (^) operator** is considered high risk for production as it allows silent updates to any version below the next major release, potentially pulling in a poisoned update. **Exact pinning** (no range operator) is the safest method to eliminate automatic resolution.
- **Lockfile Enforcement:** A lockfile (`package-lock.json`) records the **exact version** of every dependency in the tree. While it should be committed to version control to help teammates, npm ignores it during package publication, meaning consumers rely on `package.json` ranges unless strict install commands are used.
- **Install Commands:** The command `npm install` may override the lockfile based on `package.json` ranges. To ensure a reproducible and secure build, developers must use **`npm ci`** (or `yarn install --frozen-lockfile`), which fails if the lockfile and manifest are out of sync.
- **Vendoring:** For critical infrastructure, experts recommend "vendoring"—taking a frozen, audited copy of a dependency and storing it locally rather than pulling it from the internet during every build.

### 3. Publisher Security and Identity Protection

Publishing controls focus on ensuring that only the rightful maintainers can release new versions of a package.

- **Phishing-Resistant MFA:** Traditional SMS or app-based 2FA can be bypassed via Attacker-in-the-Middle attacks. The industry standard is now **WebAuthn/Passkeys** (e.g., YubiKey, TouchID) which tie authentication to a physical device.
- **Trusted Publishing & Provenance:** This creates a cryptographic link between a package and its source code. By using OIDC tokens, npm can verify a package was built in a **trusted CI environment** (like GitHub Actions) rather than on a developer's potentially compromised laptop.
- **Granular Access Tokens (GATs):** Legacy tokens are often "all-or-nothing." Modern GATs allow maintainers to restrict tokens to **specific packages, scopes, and IP ranges**, while also setting expiration dates.
- **Token Revocation:** If a device is compromised, maintainers must manually revoke tokens via the npm website, as running `npm logout` does **not** automatically invalidate them.

### 4. Advanced Detection: LLMs and Lifecycle Scripts

As attacks become more subtle, detection is moving toward analyzing the "intent" of code rather than just its static features.

- **LLM-Powered Scanning:** Traditional static analysis tools often have high false-positive rates because they cannot distinguish between a legitimate reverse shell for debugging and a malicious one. Tools like **SocketAI Scanner** use GPT-4 to identify malware intent with 99% precision by using iterative self-refinement prompts.
- **Lifecycle Script Blocking:** Malicious code is frequently executed via `postinstall` hooks. Package managers like **pnpm v11** and **Bun** now block these by default, requiring an explicit allowlist to run any untrusted code at install time.
- **Release Cooldowns:** Most malicious packages are detected within hours. Setting a **"quarantine" period** (e.g., 24-48 hours) prevents the automatic installation of extremely fresh packages that haven't been vetted by the community.
---

## Developer Roadmap: 5 Steps to Secure Your Local System

### Step 1: Disable Automatic Execution of Install Scripts

Malware often triggers the moment a package is downloaded via `preinstall`, `install`, or `postinstall` scripts. Disabling these is the highest-leverage local change you can make.

- **Action:** Configure your package manager to ignore lifecycle scripts by default.
- **Configurations:**
  - **npm (Global):**
    ```bash
    npm config set ignore-scripts true --global
    ```
  - **Yarn (v4) (`.yarnrc.yml`):**
    ```yaml
    enableScripts: false
    ```
  - **Bun (`bunfig.toml`):**
    ```toml
    [install]
    ignoreScripts = true
    ```
  - **pnpm:** Lifecycle scripts are blocked by default since v10. You can selectively allow specific packages using `allowBuilds` in `pnpm-workspace.yaml`:
    ```yaml
    allowBuilds:
      esbuild: true
    ```
    Or approve them interactively:
    ```bash
    pnpm approve-builds esbuild
    ```

### Step 2: Enforce Strict Lockfile Installations

Avoid using standard `npm install` / `yarn install` for daily work or in CI pipelines, as it may update your dependencies to malicious versions if your `package.json` specifies ranges.

- **Action:** Use strict lockfile installation commands that fail if the manifest and lockfile are out of sync.
- **Commands:**
  - **npm:** Use `npm ci` (deletes `node_modules` and installs matching the lockfile exactly).
  - **Yarn (v1):** Use `yarn install --frozen-lockfile`.
  - **Yarn (v2+):** Use `yarn install --immutable`.
  - **pnpm:** Use `pnpm install --frozen-lockfile`.
  - **Bun:** Use `bun install --frozen-lockfile`.

### Step 3: Implement a Release "Cooldown" Period

Configure your package manager to reject packages published very recently (e.g., in the last 24-48 hours). This gives the security community time to identify and pull malicious releases before they hit your machine.

- **Action:** Add the minimum release age gate config to your configuration files.
- **Configurations:**
  - **npm (`.npmrc`):** *Note: npm uses days as the unit.*
    ```text
    min-release-age=1  # 1 day
    ```
  - **pnpm (`.npmrc`):** *Note: pnpm uses minutes.*
    ```text
    minimumReleaseAge=1440  # 1440 minutes = 1 day
    ```
  - **Yarn (v4) (`.yarnrc.yml`):** *Note: Yarn uses duration strings.*
    ```yaml
    npmMinimalAgeGate: 1d
    ```
  - **Bun (`bunfig.toml`):** *Note: Bun uses seconds.*
    ```toml
    [install]
    minimumReleaseAge = 86400  # 86400 seconds = 1 day
    ```

### Step 4: Secure Local Credentials with Passkeys

Long-lived plaintext authentication tokens stored in your config file are high-value targets for token-harvesting malware.

- **Action:** Use phishing-resistant 2FA (Passkeys/WebAuthn) for your npm account, and lock down access permissions on your local configuration file.
- **Command (Locking down .npmrc on Linux/macOS):**
  ```bash
  chmod 600 ~/.npmrc
  ```
- **Command (Locking down .npmrc on Windows):**
  ```powershell
  icacls %USERPROFILE%\.npmrc /inheritance:r /grant:r %USERNAME%:F
  ```

### Step 5: Audit for "Phantom" Dependencies and Install Scripts

Review any Pull Request that modifies your lockfile for new, unexpected dependencies that have install scripts enabled.

- **Action:** Verify metadata and script footprints for new dependencies before committing/merging them.
- **Check Specific Package Scripts:** Use `npm view` to view a package's script configuration:
  ```bash
  npm view <package-name> scripts
  ```
  Check the output for the presence of `preinstall`, `install`, or `postinstall` script hooks.
- **Audit All Current Dependencies for Scripts:**
  - **npm (v8+):** Run `npm query` to list all dependencies executing install scripts:
    ```bash
    npm query ":attr(scripts, [postinstall]), :attr(scripts, [preinstall]), :attr(scripts, [install])" | jq 'map(.name) | unique'
    ```
  - **Community Tool:** Scan the local project for install scripts interactively:
    ```bash
    npx can-i-ignore-scripts
    ```


---

## Sources and Authoritative References

1.  **ArmorCode: Defending Against NPM Supply Chain Attacks.** A practical guide covering SemVer, lockfiles, and cooldown periods. [https://www.armorcode.com/blog/defending-against-npm-supply-chain-attacks-a-practical-guide]
2.  **OWASP: NPM Security Cheat Sheet.** Comprehensive best practices for developers and maintainers. [https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html]
3.  **CNCF TAG Security: Software Supply Chain Best Practices V2.** A holistic guide for producers and consumers. [PDF Source]
4.  **arXiv: Shifting the Lens: Detecting Malware in npm ecosystem with Large Language Models.** Research on using GPT-4 to detect malware intent. [https://arxiv.org/abs/2405.01234]
5.  **Mondoo: npm Supply Chain Security in 2026.** Analysis of registry-side vs. client-side defenses. [https://mondoo.com/blog/npm-supply-chain-security-2026]
6.  **GitHub / OpenJS Foundation: Secure Releases Guide 2.0.** Documentation on MFA, Passkeys, and Granular Access Tokens. [https://github.com/openjs-foundation/security-wg/blob/main/docs/npm-security-best-practices.md]
7.  **Snyk: Detect and prevent dependency confusion attacks on npm.** Detailed breakdown of private registry misconfigurations. [https://snyk.io/blog/detect-prevent-dependency-confusion-attacks-npm-supply-chain-security/]
8.  **Addie LaMarr: Your npm install Is Lying To You.** Video analysis of the Shai-Hulud worm and defensive philosophies. [https://www.youtube.com/watch?v=AddieLaMarr_NPM_Worm]
9.  **Low Level: This is the biggest hack of 2026.** Case study on the Axios supply chain compromise. [https://www.youtube.com/watch?v=LowLevel_Axios_Hack]
10. **Aman Kumar: Best Practices for Public npm Packages.** Focus on lockfiles and peer dependencies. [https://dev.to/aman_kumar_bdd40f1b711c15/best-practices-for-public-npm-packages-lock-files-publishing-dependency-management-4mmi]
