<img src="./profile-header.svg" width="100%" alt="Sargam Narsimha Rao — Systems programming and backend development, Hyderabad, India">

I’m **Sargam Narsimha Rao**, a self-taught developer based in Hyderabad, India. I build operating system components and developer tools. I’m open to **backend and software developer roles**.

[Explore my projects](#selected-projects) · [Read the snarOS handbook](https://snaros.com/#handbook) · [Browse all repositories](https://github.com/narsimhavenky05?tab=repositories)

## [snarOS](https://github.com/narsimhavenky05/snarOS_operating_system) · An operating system from scratch

My first milestone was getting `Hello from snarOS Kernel!` on screen with a 512-byte boot sector and a small C kernel. Today, the 64-bit kernel boots through UEFI in QEMU, runs user programs in separate address spaces and saves files across restarts on a virtual FAT32 disk.

In the **snarOS shell**, type `his` and press Tab to complete `history`. The same editor can complete filenames by asking the filesystem which entries match what you typed. That small interaction connects the keyboard driver, line editor and storage code.

- **Kernel** · C and x86-64 assembly, virtual memory, timer-driven scheduling and system calls.
- **Testing** · Automated builds, binary checks, hosted tests and QEMU boot and fault scenarios.
- **Status** · Experimental. The [desktop simulator](https://snaros.com/future-desktop.html) is a browser preview of the design I’m working toward. The kernel currently uses a text console.

[Kernel source](https://github.com/narsimhavenky05/snarOS_operating_system) · [Development roadmap](https://snaros.com/#roadmap) · [Shell examples](https://github.com/narsimhavenky05/snarOS_operating_system/blob/main/docs/phase52-55-shell.md) · [Website source](https://github.com/narsimhavenky05/snarOS)

## Selected projects

| Project | What you can try |
| --- | --- |
| [snarDoctor](https://github.com/narsimhavenky05/snarDoctor) | Define prerequisites in `snardoctor.toml`, then use the Python CLI to check for missing tools, files and environment variables before starting a project. |
| [snarAgent](https://github.com/narsimhavenky05/snarAgent) | Preview a rule-based plan to clean up text and remove duplicate lines. Approve it to run locally in the browser or Node.js CLI. |
| [snarMarkets](https://github.com/narsimhavenky05/snarMarkets) | [Open the dashboard](https://narsimhavenky05.github.io/snarMarkets/) to screen Indian equities, explore charts and test a watchlist with sample data or imported CSV quotes. |
| [Software Engineering Handbook](https://github.com/narsimhavenky05/snarSoftware-Handbook) | [Browse the guides](https://narsimhavenky05.github.io/snarSoftware-Handbook/) by engineering role, from backend development to site reliability. |

### Early prototypes

These four Node.js projects each focus on one problem. To try one, clone its repository and run `npm test` with Node.js 22 or later.

- [snarFlow](https://github.com/narsimhavenky05/snarFlow) orders workflow steps so prerequisites run first.
- [snarForge](https://github.com/narsimhavenky05/snarForge) validates pipeline definitions before execution.
- [snarCloud](https://github.com/narsimhavenky05/snarCloud) compares current and desired resource states to plan changes.
- [snarERP](https://github.com/narsimhavenky05/snarERP) records inventory movements in a ledger.

## Languages and tools

**Systems** · C, x86 assembly, NASM, GCC, Make, GDB, QEMU  
**Backend and web** · Python, TypeScript, JavaScript, SQL, Node.js, NestJS, React  
**Development** · Linux, Bash, Git, GitHub Actions

## Contribute

A good first contribution is a reproducible test case. If a setup check gives the wrong result, [open a snarDoctor issue](https://github.com/narsimhavenky05/snarDoctor/issues) with your operating system, tool versions, expected result and actual output. Please remove secrets and private paths from logs.
