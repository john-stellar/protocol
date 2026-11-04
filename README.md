<div align="center">
<img alt="Stellar" src="https://github.com/stellar/.github/raw/master/stellar-logo.png" width="558" />
<br/>
<strong>Creating equitable access to the global financial system</strong>
<h1>Stellar Protocol</h1>
</div>
<p align="center">
<a href="./core/README.md"><img alt="Docs: CAPs" src="https://img.shields.io/badge/docs-CAPs-blue" /></a>
<a href="./ecosystem/README.md"><img alt="Docs: SEPs" src="https://img.shields.io/badge/docs-SEPs-blue" /></a>
<a href="./lumens/README.md"><img alt="Docs: proposed STPs" src="https://img.shields.io/badge/docs-proposed%20STPs-lightgrey" /></a>
</p>

This repository is home to **Core Advancement Proposals** (CAPs) and **Stellar Ecosystem Proposals**
(SEPs).

Similar to [BIPs](https://github.com/bitcoin/bips) and [EIPs](https://github.com/ethereum/EIPs),
CAPs and SEPs are the proposals of standards to improve the Stellar protocol and related client APIs.

CAPs deal with changes to the core protocol of the Stellar network. Please see [the process for CAPs](core/README.md).

SEPs deal with changes to the standards, protocols, and methods used in the ecosystem built on top
of the Stellar network. Please see [the process for SEPs](ecosystem/README.md).

A proposed **Stellar Tokenomics Proposal** (STP) process would document policies affecting native
lumens (XLM), including fee-pool allocation, commitments, and distribution rules. The proposed
process is described in [lumens](lumens/README.md). It has not been adopted as a network governance
process; protocol changes would still require the CAP process and validator adoption.

## Repository structure

The root directory of this repository contains:

* Templates for creating your own CAP or SEP, and a proposed STP template
* `contents` directory with `[cap | sep]-xxxx` subdirectories that contain all media/script files for a given CAP or SEP document.
* core directory which contains accepted CAPs (`cap-xxxx.md` where `xxxx` is a CAP number with leading zeros, ex. `cap-0051.md`)
* ecosystem directory which contains accepted SEPs (`sep-xxxx.md` where `xxxx` is a SEP number with leading zeros, ex. `sep-0051.md`)
* `lumens` directory documenting the proposed STP process (not an adopted governance category)

Example repository structure:
```
├── CONTRIBUTING.md
├── README.md
├── cap-template.md
├── contents
│   └── cap-0003
│       └── get_offer_stats.sql
├── core
│   ├── cap-0001.md
│   ├── cap-0002.md
│   ├── cap-0003.md
│   └── README.md
├── ecosystem
│   ├── README.md
│   ├── sep-0001.md
│   ├── sep-0002.md
│   ├── sep-0003.md
├── limits
│   ├── README.md
├── lumens
│   └── README.md
├── sep-template.md
└── stp-template.md
```

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md) to learn how to contribute.

[Stellar Development Foundation]: https://stellar.org
