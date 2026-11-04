# Proposed Stellar Tokenomics Proposals (STPs)

> **Status: Proposed process, not adopted governance.** This directory is a request for discussion.
> Its presence in a fork or a pull request does not authorize any monetary-policy change,
> expenditure, or protocol upgrade.

## Purpose

STPs would provide a common, reviewable format for policy decisions concerning native lumens
(XLM) and their economic use. Topics could include:

- Allocation or retention of the protocol fee pool and future collected fees.
- Eligibility, commitments, lockups, withdrawals, and distribution mechanisms for XLM rewards.
- Issuance, burning, circulation, or supply-cap changes.
- Economic parameters connecting XLM balances or commitments to network utility.
- Distribution budgets, maximum exposure, accountability, and expiration or reconsideration rules.

The goal is to separate economic assumptions, funding authority, and measurable outcomes from
the technical consensus specifications needed to implement a policy.

## Boundaries and authority

- **CAPs:** Any change to consensus behavior, the fee-pool ledger balance, XLM supply, account
  balance semantics, or other core rules still requires an applicable Core Advancement Proposal
  and activation through the normal protocol-upgrade process. An STP is not a substitute for a CAP.
- **SLPs:** Resource-limit changes should continue to use the established Stellar Limits Proposal
  guidance. An STP can discuss the economic effects of a limit without replacing an SLP.
- **SEPs:** Ecosystem interoperability standards remain within the SEP process.
- **Fund ownership:** Protocol-controlled fee-pool XLM, Foundation-controlled XLM, and newly
  issued XLM are distinct funding sources. An STP cannot unilaterally spend another entity's funds.
- **Governance:** An STP records a policy recommendation, not a binding network vote. The decision
  maker, consultation period, and implementation authority must be specified before claiming
  any policy is approved. An accepted proposal would not itself activate a protocol upgrade.

## Proposed workflow

1. Discuss the problem, alternative policies, and affected participants publicly.
2. Open a draft using [`stp-template.md`](../stp-template.md). Use an unnumbered draft filename
   until maintainers agree to this category and establish a numbering process.
3. Disclose the source and controller of XLM, calculations and parameters, distribution methods,
   eligibility, quantitative models, risks, and affected network participants.
4. Request review from protocol maintainers, economic stakeholders, validators, and any fund
   controller whose assets would be affected. Record substantive objections and alternatives.
5. Identify required CAPs, SLPs, technical specifications, and implementation dependencies.
6. If a decision process is eventually adopted, record a disposition and links to the actual
   approval and implementation. Until then, all proposals remain discussion drafts.

## Required analysis

Each proposed policy should supply:

- A precise funding source, amount available, funding authority, and how availability is verified.
- Formal allocation and eligibility rules, with units, bounds, timing, rounding, and custody.
- Baselines and alternatives, including leaving the fee pool unchanged where relevant.
- Models of circulating supply, net issuance, economic concentration, and long-term solvency.
- Attacker incentives, Sybil resistance, manipulation risks, and interactions with fee pricing.
- Effects on participants with small balances and on access to the network.
- Sunset, emergency halt, change-management, and any clawback or recovery constraints.
- Public metrics, data sources, monitoring frequency, and criteria for re-evaluation.

## Illustrative questions

An allocation proposal for the fee pool should explain whether funds would be retained or
distributed, whether rewards depend on XLM commitments, how caps would constrain distributions,
and what would happen if fees fell or eligible committed balances grew. A proposal involving
new issuance must separately quantify its effects and identify the specific consensus changes.

## Draft index

No numbered STPs have been accepted or assigned under this proposed process.

Related existing specifications include [CAP-0026](../core/cap-0026.md), which disabled
the former inflation mechanism, and the [SLP process](../limits/README.md).
