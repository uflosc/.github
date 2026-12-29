<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/uflosc-lockup-on-dark.svg">
    <img src="assets/uflosc-lockup-on-light.svg" alt="uflosc" width="480">
  </picture>
</p>

<p align="center"><b>One way to run every machine and every cloud.</b><br>
<sub>a <a href="https://falkoss.org">falkOSS</a> project</sub></p>

uflosc is meant to bring your own computers, rented servers and accounts at cloud providers under one interface, with
one description of what should run. A machine or a cloud connects in one of three ways:

- **Hypervisor** – uflosc on the bare machine, running virtual machines: first x86-64, then arm64, later RISC-V.
- **Agent** – a small program on a system you already have, such as a Mac mini or a Linux server.
- **Adapter** (planned) – a translator to another cloud: first IONOS, later others such as AWS, Google Cloud or Azure. Anyone can
  write one.

The goal is an open protocol that providers can support themselves, and moving from one cloud to another with a plan you
can read first. uflosc begins in Europe, where the law gives customers the right to switch providers.

**uflosc** is free software – everything included, no telemetry.

> **Status:** early – the first [release](https://github.com/uflosc/uflosc/releases) plans and runs virtual machines and
> networks on your own computers, tried on few machines so far. Start with the [documentation](https://uflosc.dev) or the
> [whitepaper](https://github.com/uflosc/whitepaper).

### Same rules as falkOSS

- **Free licences** – AGPL-3.0-or-later; contributions with a DCO sign-off, no CLA.
- **Everything included** – one edition, every feature free; no paid tiers, nothing held back.
- **No telemetry** – nothing phones home.
- **In the open** – issues, plans, reviews and decisions happen in public.

### The name

```
Universal   any hardware, any size, any provider
Free Libre  use, study, change and share it
Open Source the code is public
Cloud       machines, networks and storage as one
            → uflosc
```

*uflosc* stands for **U**niversal **F**ree **L**ibre **O**pen **S**ource **C**loud, spoken “you-flosk”. *Universal* is the promise:
the same cloud on any hardware, so that moving from one provider to another stays easy. The command is `ufl`.

### Repositories

| Repository | What |
|---|---|
| [uflosc](https://github.com/uflosc/uflosc) | the software and its documentation ([uflosc.dev](https://uflosc.dev)) |
| [whitepaper](https://github.com/uflosc/whitepaper) | the whitepaper – Markdown, set to PDF with Typst |
| [brand](https://github.com/uflosc/brand) | the brand kit – logo, colours, icons |
| [website](https://github.com/uflosc/website) | the landing page |

<sub>uflosc is free software and a project of <a href="https://falkoss.org">falkOSS</a> – falkOSS – Falcon Lake Open Source Software gUG (haftungsbeschränkt) i. G., from Falkensee.</sub>
