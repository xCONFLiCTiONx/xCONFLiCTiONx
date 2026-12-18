<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101820,55:173B4D,100:00B894&height=210&section=header&text=xCONFLiCTiONx&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=SOFTWARE%20BUILT%20WITH%20INTENTION&descAlignY=61&descSize=16&animation=fadeIn" width="100%" alt="xCONFLiCTiONx — Software built with intention"/>

[![Website](https://img.shields.io/badge/Website-xconflictionx.cc-173B4D?style=for-the-badge&logo=firefox&logoColor=white)](https://xconflictionx.cc/)
[![GitHub](https://img.shields.io/badge/GitHub-xCONFLiCTiONx-24292F?style=for-the-badge&logo=github)](https://github.com/xCONFLiCTiONx)
[![Project Videos](https://img.shields.io/badge/Project%20Videos-Watch-CC0000?style=for-the-badge&logo=youtube)](https://xconflictionx.cc/videos/)
[![Windows Certificate](https://img.shields.io/badge/Windows-Code%20Signing%20Certificate-167D5A?style=for-the-badge&logo=windows)](https://xconflictionx.cc/certs/)

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3200&pause=900&color=00B894&center=true&vCenter=true&width=760&lines=Real+problems.+Practical+software.;AI+is+a+tool%2C+not+a+development+environment.;Build+the+system.+Configure+the+tools.+Verify+the+result.;Local-first+when+it+makes+sense.+Cloud+when+it+helps." alt="Real problems. Practical software."/>

</div>

---

## Navigate

| | Topic | | Topic |
|:--|:--|:--|:--|
| 👋 | [About the developer](#about-the-developer) | 🧠 | [Developing with AI](#developing-with-ai-the-real-world-version) |
| 🧰 | [Windows workstation](#1-the-windows-development-workstation) | 🖥️ | [Optional xServer](#2-the-optional-xserver) |
| 🌐 | [Network and remote access](#3-network-and-remote-access) | 🔒 | [Security model](#4-security-model) |
| 🤖 | [AI, models and memory](#5-ai-models-and-memory) | 🔁 | [Development workflow](#6-the-development-workflow) |
| 🚀 | [Getting started](#getting-started) | 🧩 | [Software and projects](#software-and-projects) |
| 🪟 | [Windows certificate](#installing-the-windows-code-signing-certificate) | 📖 | [Glossary](#glossary) |

---

## About the developer

I'm an independent software developer who builds practical tools around problems I encounter in everyday computing and technology. My work spans Windows desktop software, system utilities, Android and Wear OS applications, browser extensions, and self-hosted services.

I use AI as a development partner, but generated code is not finished software. I define what a project should do, establish its architecture and constraints, direct the tools, inspect the implementation, run it, test it, and refine it until it behaves as intended.

I didn't arrive at this approach by assuming AI would get everything right. I arrived at it by discovering what happens when you try to build real software with AI in an environment that isn't properly prepared.

## Developing with AI: the real-world version

AI has made software development more accessible, but it has also exposed a misconception: **you cannot reliably build and maintain substantial software by simply telling an AI what you want and expecting it to figure out everything else.**

A capable model is only one part of the equation.

An AI coding agent needs a correctly configured development machine, access to the right tools, a usable terminal, project-specific instructions, an understanding of the repository, build and test capabilities, and a controlled way to inspect its own work. It needs accurate context about what already exists and what must not be changed.

Without those things, even an excellent model can waste time, misunderstand a project, make assumptions, repeat failed approaches, or produce code that looks plausible but doesn't work.

### The development ecosystem

| Layer | What it contributes |
|---|---|
| 🧠 **AI model** | Reasoning, code generation, analysis and problem solving. |
| 🖥️ **Workstation** | CPU, RAM, storage, operating system and development tools. |
| 🧰 **Agent and IDE** | The interface that lets AI inspect files, use terminals and work on a project. |
| 📚 **Project context** | README files, architecture notes, AGENTS.md, instructions and conventions. |
| 🔧 **Toolchain** | Compilers, SDKs, runtimes, package managers, Git and build systems. |
| 🧪 **Verification** | Builds, tests, logs, terminal output and actual application behavior. |
| 🗂️ **Version control** | Checkpoints, branches, diffs, commits and recovery. |
| 🌐 **Infrastructure** | Optional shared services, local inference, backups and remote access. |

The model does not replace these layers. It works through them.

### Thinking versus execution speed

Not every task needs the same amount of reasoning. A model performing extended reasoning can be considerably slower than one executing a straightforward, well-defined task. That does not mean extended reasoning is always necessary.

For routine work—formatting, repetitive implementation, simple changes, known fixes and well-scoped tasks—a fast response mode with less deliberation can be extremely effective. For unfamiliar architecture, complicated debugging, security-sensitive changes or decisions with broad consequences, deeper reasoning is worth the additional time.

**Fast execution is not a substitute for verification.** A quick answer still needs a successful build, a real test or other evidence that the change works.

---

## 1. The Windows development workstation

<sub>THE PRIMARY DEVELOPMENT ENVIRONMENT</sub>

The Windows PC is the main workspace. It is where projects are edited, built, tested, committed and released. A separate server is useful, but it is not a requirement for developing software.

### Recommended workstation foundation

| Component | Purpose |
|---|---|
| Windows 11 Pro, 64-bit | Main operating system and native Windows development platform. |
| Git for Windows | Source control, branches, diffs, commits and remote repositories. |
| PowerShell | Automation, diagnostics, setup and repeatable development tasks. |
| AI-enabled IDE or code editor | Project editing and agent-based development. |
| Windows SDK and .NET SDK | Native Windows APIs, C# and .NET applications. |
| Visual Studio Build Tools | C++ and Windows-native compilation when required. |
| Python | Scripting, utilities, APIs and automation. |
| Go | Native command-line tools and services where appropriate. |
| Android Studio | Android and Wear OS development. |
| Android SDK and ADB | Android platform tools, deployment and device diagnostics. |
| Java JDK | Android and JVM build tooling. |

Install only the SDKs and toolchains required by the projects you intend to build. There is no benefit in loading every compiler and runtime onto a machine unnecessarily.

### Configure the workstation

1. **Update Windows.** Install current Windows, driver and security updates.
2. **Install Git.** Configure your identity, SSH access and repository credentials.
3. **Install development tools.** Set up your IDE, PowerShell, SDKs, compilers and runtimes.
4. **Organize project storage.** Keep repositories in predictable workspace directories.
5. **Configure SSH.** Use an Ed25519 key for Git hosting and authorized server administration. Protect the private key and never commit it.
6. **Verify the toolchain.** Make sure the IDE and terminal use the intended installations.

Example checks in PowerShell:

```powershell
clear
git --version
pwsh --version
python --version
go version
dotnet --info
adb version
java -version
```

Some commands will be unavailable if you haven't installed the corresponding tool. That is expected; install what your projects need.

### Prepare projects for AI agents

This is one of the most important parts of the setup.

Give every substantial repository a clear project entry point:

- **README.md** — what the software does, how to build it and how to run it.
- **AGENTS.md** — instructions for AI coding agents: architecture, conventions, constraints, build commands and prohibited changes.
- **Architecture documentation** — explain important components and how they communicate.
- **Build and test instructions** — commands that can be executed and their expected results.
- **Configuration templates** — document required settings without publishing real credentials.
- **Git history** — keep changes reviewable and recoverable.

A global instruction file can establish your general development preferences. A repository-level AGENTS.md should provide details that apply only to that project.

Do not expect an agent to remember every repository or infer undocumented requirements correctly. Put important knowledge where the agent can actually read it.

### Git is part of the safety system

Use Git throughout development, not just when a project is finished.

- Inspect the working tree before making changes.
- Use branches or commits as recovery points.
- Review diffs before accepting large changes.
- Build and test after meaningful changes.
- Never let an agent overwrite unrelated work without review.
- Keep secrets, private keys, tokens, databases and generated artifacts out of source control.

AI can make changes quickly. Git makes those changes manageable.

---

## 2. The optional xServer

<sub>A SHARED HOME-SERVER ENVIRONMENT</sub>

A dedicated server makes the development ecosystem easier to manage, but it is optional. You can develop entirely on your Windows PC without owning a server.

I use **xServer** as a lightweight Ubuntu-based host for selected services. It provides a central place for local infrastructure, monitoring, shared services and controlled remote access.

The design goal is to keep the server useful without turning it into another resource-hungry workstation.

### What the server provides

- **Ubuntu Server** — a Linux environment for long-running services.
- **systemd** — service management, startup and recovery.
- **Python services** — lightweight dashboards and service endpoints.
- **Ollama** — local model inference for tasks suited to available hardware.
- **Cloudflared** — outbound Cloudflare Tunnel connectivity for authorized remote access.
- **SSH** — administration and controlled Git access.
- **UFW** — host-level firewall enforcement.
- **Monitoring** — visibility into CPU, memory, storage, services and network activity.

➡️ [View xServer on GitHub](https://github.com/xCONFLiCTiONx/xServer)

### Example hardware

My current server is deliberately modest:

| Resource | Example configuration |
|---|---|
| Hardware | Dell OptiPlex 3070 Micro |
| Processor | Intel Core i5-9500, 6 cores |
| Memory | 8 GB RAM |
| Operating system | Ubuntu Server 26.04 LTS |
| Graphics | CPU-based inference; no useful dedicated GPU |
| Service management | systemd |
| Main purpose | Infrastructure, lightweight services and selected local inference |

This is enough for the services I choose to run. It is not enough to run every modern AI model efficiently.

**The server is an infrastructure host, not a high-performance AI workstation.** That distinction matters when deciding what to install and where to run it.

### Installing an xServer-style environment

For a dedicated Linux machine, start with a supported Ubuntu Server installation.

1. Install Ubuntu Server on the machine.
2. Create a dedicated administrative user.
3. Apply system updates.
4. Configure a stable LAN address or DHCP reservation on your router.
5. Install and enable SSH.
6. Configure SSH key authentication and test access from Windows.
7. Enable UFW with a default-deny incoming policy.
8. Install only the services you actually need.
9. Run long-lived applications under dedicated, unprivileged service accounts where practical.
10. Manage services with systemd and inspect logs with journalctl.
11. Keep configuration, credentials, databases and runtime state outside Git.
12. Document every service, its bind address, dependencies and intended access.

Initial Ubuntu setup example:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y git curl ca-certificates openssh-server ufw python3
sudo systemctl enable --now ssh
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH from your trusted LAN only.
sudo ufw allow from <YOUR_LAN_CIDR> to any port 22 proto tcp

sudo ufw enable
sudo ufw status verbose
```

Replace YOUR_LAN_CIDR with your actual trusted network range. Do not blindly copy example network addresses into a live firewall.

Before enabling a restrictive firewall remotely, verify that your SSH rule matches your actual network and keep a recovery method available.

### A server is not limited to dedicated hardware

| Option | Good for | Limitations |
|---|---|---|
| Dedicated mini PC | Always-on Linux services and predictable operation. | Requires separate hardware. |
| Raspberry Pi | Lightweight network services, monitoring and small utilities. | Limited RAM, CPU and architecture compatibility. |
| Ubuntu VM on Windows | Linux services without buying a separate server. | Shares PC resources; depends on the host being available. |
| WSL2 | Linux development, testing and personal services. | Requires extra work for persistent, always-on server behavior. |

If you don't have a spare mini PC, you can run an Ubuntu virtual machine on Windows using Hyper-V, provided your Windows edition and hardware support it. Give the VM sufficient memory, CPU, storage and network access.

A Raspberry Pi is also a reasonable starting point for lightweight services. Check the architecture and dependencies of each application before deployment. Do not assume an x86 application or binary will run unchanged on ARM.

For an always-on environment, a dedicated Ubuntu VM or Linux host is generally easier to manage than relying on a development session to stay open.

---

## 3. Network and remote access

<sub>PRIVATE BY DESIGN</sub>

A home server should not need to be directly exposed to the public internet to be useful remotely.

My preferred architecture uses a capable router, host firewall rules, and Cloudflare Tunnel for selected remote access.

### Network architecture

```mermaid
flowchart TB
    WAN((Internet))
    CF[Cloudflare Network]
    TUN[Cloudflared Tunnel]
    ROUTER[Home Router<br/>MikroTik or Ubiquiti]
    PC[Windows Development PC]
    SERVER[Ubuntu xServer]
    SERVICES[Selected Local Services]

    WAN <--> CF
    CF <--> TUN
    TUN --> SERVER
    ROUTER --> PC
    ROUTER --> SERVER
    SERVER --> SERVICES
```

The router protects the home network. The server firewall limits access to individual services. Cloudflare Tunnel provides a controlled outbound path for the specific remote services I choose to make available.

### Router and host configuration

Use a router with a real firewall and VLAN/network segmentation capabilities if your environment requires them. MikroTik RouterOS and Ubiquiti UniFi are two options.

At a minimum:

- Use a default-deny WAN inbound firewall policy.
- Do not create public port-forwarding rules to the server.
- Restrict server management to trusted LAN devices.
- Restrict individual service ports to the clients that need them.
- Disable unnecessary services and router management from the WAN.
- Use strong router administrator credentials and current firmware.
- Keep IoT and untrusted devices separate from sensitive infrastructure where practical.
- Review firewall rules rather than assuming they are correct.

### Cloudflare Tunnel is not a public server port

Cloudflared establishes an outbound connection from your server to Cloudflare. This avoids opening an unsolicited inbound port on your home router.

For remote access:

1. Install cloudflared on the server.
2. Create a tunnel in your Cloudflare account.
3. Configure only the specific hostname and local service you need.
4. Put an appropriate Cloudflare Access identity policy in front of administrative or private services.
5. Keep the origin service bound to loopback whenever possible.
6. Verify that direct WAN access is unavailable.
7. Keep tunnel credentials outside the repository and restrict their filesystem permissions.

**Do not publish your entire LAN, a generic server proxy, SSH, database ports or an unrestricted administration interface.**

Cloudflare Tunnel is a transport path, not a replacement for your router firewall, host firewall or access policy. A hostname should not be considered private merely because it uses Cloudflare.

---

## 4. Security model

Security is not a single product or setting. It is the result of several controls working together.

| Layer | Responsibility |
|---|---|
| Router firewall | Blocks unsolicited external access and controls network traffic. |
| Host firewall | Restricts which devices can reach server services. |
| SSH keys | Provides controlled administrative authentication. |
| Cloudflare Access | Authenticates approved remote users before access. |
| Service permissions | Limits what each service account can do. |
| Git hygiene | Prevents credentials and private runtime data from entering repositories. |
| Backups | Provides a recovery path for data and project work. |
| Monitoring and logs | Helps identify service failures and unexpected behavior. |

### Important operating rules

- Never commit API keys, access tokens, passwords, private SSH keys or Cloudflare credentials.
- Do not bind internal services to every network interface unless LAN access is explicitly required.
- Do not expose Ollama, internal APIs, databases or administration endpoints directly to the internet.
- Do not run a web application as root just to make deployment easier.
- Use dedicated service accounts and least-privilege permissions.
- Keep operating systems, router firmware and dependencies updated.
- Test firewall changes from the intended client.
- Keep a recovery route before changing SSH or remote access settings.
- Back up important data and periodically test restoration.

The objective is straightforward: **the server should be reachable only through the access paths you intentionally configure.**

---

## 5. AI, models and memory

<sub>THE HARDWARE REQUIREMENT PEOPLE OFTEN OVERLOOK</sub>

AI capability is not determined by the model name alone. Hardware, memory, context length, inference settings and the amount of reasoning requested all affect performance.

### Why RAM matters

Running a model locally requires memory for more than the model file itself.

You also need memory for:

- Model weights.
- Context and KV cache.
- Runtime overhead.
- The operating system and background services.
- Other applications competing for resources.

Larger models and longer context windows can increase memory requirements significantly. A GPU can accelerate inference, but it also needs sufficient VRAM or shared memory.

A machine that can technically load a model may still be too constrained to run it comfortably.

### My approach: local infrastructure plus cloud intelligence

My 8 GB server is useful for lightweight local inference and infrastructure services. For coding and complicated reasoning tasks, I use a paid Gemini service rather than expecting that small server to perform like a high-memory AI workstation.

That is a deliberate division of work:

| Workload | Preferred environment |
|---|---|
| Lightweight local inference | xServer and Ollama, within available memory. |
| Simple, repetitive tasks | Fast model responses with limited deliberation. |
| Complex coding and architecture | A capable hosted model with deeper reasoning. |
| Build and runtime verification | Actual local development tools and test environments. |
| Persistent project knowledge | Repository documentation and agent instructions. |

You do not need to run a huge model locally to build useful software with AI.

### Thinking consumes time

A model that spends more time reasoning can take considerably longer to respond. That extra computation can be valuable for difficult tasks, but it is not automatically beneficial for every request.

Configure the model and agent for the work being performed:

- Use lower reasoning effort for well-defined, routine implementation.
- Use deeper reasoning for complex debugging, architecture and high-impact changes.
- Keep context focused on the actual repository and task.
- Avoid repeatedly feeding the model unrelated files and logs.
- Require concrete verification rather than trusting a confident explanation.

The goal is not to turn thinking off permanently. It is to avoid spending expensive reasoning time on work that does not need it.

### Local AI is optional

You can use hosted AI services entirely from your Windows workstation. You can also combine hosted models with a local inference server.

If you want to host AI locally, size the machine for the model and context you actually intend to use. Do not assume that a 4 GB Raspberry Pi or an 8 GB mini PC will efficiently run a large coding model.

Start with a small model, a short context and a measured workload. Watch memory use and response times before increasing model size.

---

## 6. The development workflow

A reliable AI development process is a repeatable loop—not a single prompt.

```mermaid
flowchart TD
    A[Define the actual requirement] --> B[Inspect repository and existing behavior]
    B --> C[Read project instructions and architecture]
    C --> D[Plan a scoped implementation]
    D --> E[Make the change]
    E --> F[Build and run tests]
    F --> G{Does it work?}
    G -- No --> H[Inspect real errors and diagnostics]
    H --> C
    G -- Yes --> I[Review the diff and side effects]
    I --> J[Commit a verified change]
    J --> K[Document important decisions]
```

### The practical rules

1. **Establish the facts first.** Inspect the repository, current configuration, build output and existing behavior.
2. **Define the outcome.** Describe what should change and what must remain unchanged.
3. **Keep the scope controlled.** Avoid unrelated refactoring during a targeted fix.
4. **Give the agent the right tools.** It needs access to the terminal, compiler, tests and relevant project files.
5. **Use actual diagnostics.** Terminal output, logs and test failures are more useful than guesses.
6. **Verify the result.** A successful edit is not a successful build, and a successful build is not proof that the application behaves correctly.
7. **Review the changes.** Inspect the diff and check for unintended modifications.
8. **Preserve working states.** Commit meaningful, verified progress and keep a recovery path.

This is the difference between generating code and engineering software.

---

## Software and projects

I build across several areas rather than focusing on a single language or platform.

<details open>
<summary><strong>🪟 Windows applications and system utilities</strong></summary>

Native Windows applications, desktop tools, system integrations, file management utilities, diagnostics and performance-focused software.

Typical technologies include C#, .NET, C++, Win32, Windows APIs, PowerShell and WPF.

</details>

<details>
<summary><strong>📱 Android and Wear OS</strong></summary>

Native mobile and wearable applications, device integrations, companion experiences and practical tools designed around real-world use.

Typical technologies include Kotlin, Jetpack Compose, Android SDK and Wear OS.

</details>

<details>
<summary><strong>🌐 Browser extensions and web applications</strong></summary>

Privacy-focused browser extensions, local-first web tools, dashboards and applications that integrate with locally hosted services.

Typical technologies include JavaScript, HTML, CSS, browser extension APIs, Python and HTTP services.

</details>

<details>
<summary><strong>🖥️ Self-hosted infrastructure</strong></summary>

Linux services, monitoring, local inference, network utilities, Git infrastructure and supporting tools that make the rest of the ecosystem work.

Typical technologies include Ubuntu, Python, systemd, Ollama, SSH, Git, UFW and Cloudflare Tunnel.

</details>

Explore the available projects and source code:

- [GitHub repositories](https://github.com/xCONFLiCTiONx?tab=repositories)
- [Project showcase and videos](https://xconflictionx.cc/videos/)
- [Developer website](https://xconflictionx.cc/)

### Project setup guides

Start from a clean computer and follow the complete installation walkthroughs:

- [xBackup — Windows, Linux/xServer and Google Drive](https://github.com/xCONFLiCTiONx/xBackup/blob/main/Guide.md)
- [xPrivacyGuard — Windows, Android, Chrome and optional xServer filters](https://github.com/xCONFLiCTiONx/xPrivacyGuard/blob/main/Guide.md)
- [xEmulator — Windows Android gaming environment](https://github.com/xCONFLiCTiONx/xEmulator/blob/main/Guide.md)

---

## Getting started

You do not need to reproduce my entire environment to use or build my software. Start with the workstation, then add infrastructure only when a project needs it.

### A sensible setup order

- [ ] Install and update Windows.
- [ ] Install Git and configure repository access.
- [ ] Install an IDE or AI-enabled development environment.
- [ ] Install the SDKs and compilers required by your chosen project.
- [ ] Configure project instructions and build documentation.
- [ ] Verify that you can build and run a project without AI assistance.
- [ ] Configure your AI agent to inspect files and run the appropriate tools.
- [ ] Add an optional Ubuntu server if shared services or local inference are useful.
- [ ] Secure remote access before making any service remotely reachable.
- [ ] Establish a backup and Git workflow.

### Start without a server

A Windows PC with the required SDKs, Git and an AI coding tool is enough to get started. Hosted AI can provide the reasoning and coding capability without requiring local model hardware.

### Add xServer when it solves a real problem

A server becomes useful when you want shared services, local inference, monitoring, centralized infrastructure or remote access to selected tools.

The server should support your development workflow—not become a requirement for every application.

---

## Installing the Windows code-signing certificate

<sub>VERIFY THE PUBLISHER BEFORE INSTALLING SOFTWARE</sub>

Windows installers published by xCONFLiCTiONx may be signed with the xCONFLiCTiONx code-signing certificate.

<div align="center">

[![Download Certificate](https://img.shields.io/badge/DOWNLOAD-PUBLIC%20CERTIFICATE-167D5A?style=for-the-badge&logo=windows&logoColor=white)](https://xconflictionx.cc/certs/xCONFLiCTiONx.cer)
[![Certificate Information](https://img.shields.io/badge/VIEW-CERTIFICATE%20INFORMATION-173B4D?style=for-the-badge)](https://xconflictionx.cc/certs/)

</div>

### Certificate details

| Field | Value |
|---|---|
| Publisher | xCONFLiCTiONx |
| Algorithm | RSA-3072 / SHA-256 |
| SHA-1 thumbprint | C48A1389B4888A58BE96A19F0135A72B4B038619 |
| Official certificate page | [xconflictionx.cc/certs](https://xconflictionx.cc/certs/) |

### Install for the local Windows machine

Only install this certificate if you intend to trust software signed by this publisher. Installing it into the local machine's Root store establishes trust in that certificate on that computer. The Trusted Publishers store identifies the publisher as trusted for applicable software-signing scenarios.

Download it from the official website and verify the thumbprint before importing.

Run PowerShell as Administrator:

```powershell
$certPath = "$env:TEMP\xCONFLiCTiONx.cer"
Invoke-WebRequest -Uri "https://xconflictionx.cc/certs/xCONFLiCTiONx.cer" -OutFile $certPath

$cert = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new($certPath)
$expected = "C48A1389B4888A58BE96A19F0135A72B4B038619"
$actual = $cert.Thumbprint.Replace(" ", "").ToUpperInvariant()

if ($actual -ne $expected) {
    throw "Certificate thumbprint mismatch. Do not install."
}

Import-Certificate -FilePath $certPath -CertStoreLocation "Cert:\LocalMachine\Root"
Import-Certificate -FilePath $certPath -CertStoreLocation "Cert:\LocalMachine\TrustedPublisher"
```

You can inspect a downloaded installer's signature in PowerShell:

```powershell
Get-AuthenticodeSignature "C:\Path\To\Installer.exe" |
    Format-List Status, StatusMessage, SignerCertificate
```

A valid signature helps verify the publisher and whether the signed file has been modified. Installing a certificate does not prove that an application is safe, and it does not guarantee that Windows SmartScreen reputation checks or every Defender warning will disappear.

If you are unsure, do not install the certificate or run the installer.

---

## Glossary

| Term | Meaning |
|---|---|
| **AI agent** | An AI system that can inspect project files and use tools to perform development tasks. |
| **Context** | Project information, instructions and conversation material available to a model. |
| **Reasoning / thinking** | Additional model computation used to work through more difficult problems. |
| **Inference** | The process of running a trained model to generate an output. |
| **LLM** | Large Language Model; an AI model trained to understand and generate language. |
| **Ollama** | Software for running and managing local language models. |
| **RAM** | System memory used by applications, models and runtime data. |
| **VRAM** | Graphics memory used by a GPU, including for accelerated model inference. |
| **Context window** | The amount of input and conversation information a model can consider at once. |
| **KV cache** | Memory used to retain attention information while generating responses. |
| **IDE** | Integrated Development Environment; software for editing, building and debugging projects. |
| **SDK** | Software Development Kit; tools and libraries used to build for a platform. |
| **Git** | Distributed version control used to track and manage source-code changes. |
| **systemd** | Linux service and system manager. |
| **SSH** | Encrypted protocol used for remote administration and secure communication. |
| **UFW** | Uncomplicated Firewall, a Linux firewall management interface. |
| **Cloudflare Tunnel** | An outbound connection that provides access to selected local services without opening inbound router ports. |
| **Cloudflare Access** | Identity-based access controls for protected applications. |
| **Local-first** | An approach that prioritizes local control and local data handling where practical. |
| **Zero trust** | A security approach that verifies access instead of automatically trusting a network location. |
| **Agent instructions** | Project or global guidance files, such as AGENTS.md, that tell coding agents how to work. |

---

<div align="center">

### Build the environment. Understand the system. Verify the software.

I use AI to expand what one developer can build, but the responsibility for the architecture, the decisions and the finished software remains with the developer.

**The tools matter. The environment matters. The engineering still matters.**

[![Website](https://img.shields.io/badge/xCONFLiCTiONx-Website-173B4D?style=for-the-badge)](https://xconflictionx.cc/)
[![GitHub](https://img.shields.io/badge/Explore%20the%20Code-GitHub-24292F?style=for-the-badge&logo=github)](https://github.com/xCONFLiCTiONx)
[![Videos](https://img.shields.io/badge/Watch%20the%20Projects-YouTube-CC0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@xCONFLiCTiONx)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00B894,55:173B4D,100:101820&height=100&section=footer" width="100%" alt=""/>

</div>
