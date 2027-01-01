<img src="./profile-header.svg" width="100%" alt="Sargam Narsimha Rao — Systems programming and backend development, Hyderabad, India">

I'm Narsimha, a self-taught programmer from Hyderabad. I studied commerce and learned to code alongside my day job. These days, most of my coding time goes into [snarOS](https://github.com/narsimhavenky05/snarOS_operating_system).

## How snarOS started

I wanted to know what happens between pressing the power button and seeing something on the screen. So I wrote a 512-byte boot sector in assembly and a small kernel in C. One of the first things I got it to print in QEMU was `Hello from snarOS Kernel!`

Back then, printing a letter meant writing directly to VGA memory at `0xB8000`. I've since moved from 32-bit BIOS boot to 64-bit UEFI. Now I can boot snarOS, write a file, restart the virtual machine and read it back.

Lately I've been working on the shell. Here's a small example of how Tab completion works. If the only matches are `notes.txt` and `novel.txt`, pressing Tab after `cat n` gets you as far as `cat no`. After that, it's up to you.

I keep [a development journal](https://snaros.com/#devlog) and [a handbook](https://snaros.com/#handbook) as I go. The kernel still runs in a text console. The [desktop you can try in your browser](https://snaros.com/future-desktop.html) is my sketch of where I'd like to take it.

## Other things I'm building

- [snarMarkets](https://github.com/narsimhavenky05/snarMarkets) started as [one stock card](https://narsimhavenky05.github.io/snarMarkets/learning/01-stock-card/) while I was learning JavaScript. It grew into [a dashboard](https://narsimhavenky05.github.io/snarMarkets/) with charts, a screener and a watchlist. The built-in prices are sample data.
- [snarDoctor](https://github.com/narsimhavenky05/snarDoctor) checks whether you have the tools, files and environment variables a project needs before you try to run it.
- [snarAgent](https://github.com/narsimhavenky05/snarAgent) lets you preview a sequence of text edits, like trimming spaces and removing duplicate lines, before applying them locally.
- [Software Engineering Handbook](https://narsimhavenky05.github.io/snarSoftware-Handbook/) is where I organise programming notes by role. Here's the [source](https://github.com/narsimhavenky05/snarSoftware-Handbook).

I also have a few small Node.js experiments in progress. I'm working on workflow ordering in [snarFlow](https://github.com/narsimhavenky05/snarFlow), pipeline validation in [snarForge](https://github.com/narsimhavenky05/snarForge), resource planning in [snarCloud](https://github.com/narsimhavenky05/snarCloud) and inventory tracking in [snarERP](https://github.com/narsimhavenky05/snarERP).

---

I'm looking for a backend or software developer role. I work with Python, JavaScript, TypeScript, Node.js and SQL. For snarOS, I use C, assembly, GCC, GDB and QEMU.

If you try one of my projects and get stuck, feel free to open an issue in that repo. Even knowing which step was confusing helps me improve the docs.
