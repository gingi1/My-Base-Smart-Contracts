# Base Builder DApp — project overview

Draft for funding preparation · Updated 15 December 2026 · Not submitted

## Short introduction

I am Günter Wiestner, an independent builder documenting my development work on Base as gingi.base.eth. I built Base Builder DApp to bring my dynamic NFT and governance contracts into one usable interface. Visitors can inspect contract activity without a wallet, while connected users can mint a Builder Pass, upgrade an NFT, create a proposal and vote, subject to the contracts' rules.

## Project and evidence

| Resource | Link or identifier |
| --- | --- |
| Live DApp | https://my-base-smart-contracts.vercel.app/ |
| Public source | https://github.com/gingi1/My-Base-Smart-Contracts |
| Video demo | [Base Builder DApp — Builder Code Demo](https://github.com/gingi1/My-Base-Smart-Contracts/releases/tag/demo-2026-12-14) (`base-builder-demo.mp4`) |
| Builder Code | bc_89r3uyji |
| Attribution evidence | [BUILDER_CODE.md](BUILDER_CODE.md) |
| Verified transaction | https://basescan.org/tx/0x27ae17f6c235ece909dd14437121510a91cb0a850f40495a57c6693a6631097b |
| Contract verification notes | [VERIFICATION.md](VERIFICATION.md) |
| Development history | [MILESTONES.md](MILESTONES.md) and [CHANGELOG.md](CHANGELOG.md) |

## Purpose and intended audience

I started with individual Solidity experiments. The DApp makes their interactions and resulting events accessible in one place. My intended audience is people exploring NFTs and simple governance on Base who want to inspect a small, publicly documented implementation. This is an educational prototype; broader user demand has not yet been validated.

The wallet-free Onchain Activity Center shows mints, level-ups, proposal creation and votes, with timestamps and BaseScan links. It can search older block ranges. Transaction flows include simulation, network/account checks, submission locking and confirmation feedback.

## What is shipped

- HTML/CSS/JavaScript frontend hosted on Vercel, using ethers v5.
- Existing dynamic NFT and governance deployments on Base Mainnet.
- Builder Pass ownership, supply and level views.
- Mint, level-up, proposal creation and voting interfaces.
- Public activity browsing without a wallet.
- ERC-8021 attribution across all four write actions using the registered Builder Code.
- Public source, MIT license, security notes and development documentation in this repository.

## What has been demonstrated

On 14 December 2026, a successful NFT level-up transaction was checked in the Base Dashboard. It displayed **Attributed to Base Builder DApp** and detected **bc_89r3uyji**. The deployed frontend contains the integration.

This is a builder-operated verification transaction. It is not evidence of independent users, product-market fit, trading volume or revenue. The other three attributed write actions still need separate onchain verification. Earlier functional tests are recorded in the existing project documents and should be distinguished from the new attribution tests.

## Related work

I also built the [Base Network Monitor](https://guenterwiestner.com/base-network-monitor/), with [public WordPress plugin source](https://github.com/gingi1/base-network-monitor). It displays growthepie network metrics and daily native USDC-supply samples, with comparisons, an interactive chart and expandable tables. It is a read-only companion project, not the transaction-generating DApp.

My [digital tool-loan receipt prototype](https://github.com/gingi1/tool-loan-base) demonstrates two-party confirmations on Base Sepolia and includes a documented test flow and linked video demo. It remains a separate testnet project.

## Proposed next milestones

These are proposed deliverables, not commitments or completed work. Timing and funding would be agreed only after reviewing a suitable program.

| Priority | Deliverable | Acceptance evidence |
| --- | --- | --- |
| 1 | Verify remaining attributed write actions | Successful mint, proposal and vote hashes checked for the registered code |
| 2 | Test transaction edge cases | Documented rejection, simulation failure, account/network change and duplicate-click results |
| 3 | Improve mobile and keyboard usability | Recorded checks of the primary flows at narrow widths and with keyboard navigation |
| 4 | Review the published DApp walkthrough | [Video demo published](https://github.com/gingi1/My-Base-Smart-Contracts/releases/tag/demo-2026-12-14); full recording review remains pending |
| 5 | Collect external feedback | Record actual participant count, issues and resulting changes without invented adoption metrics |

## Support I would explore

Product feedback, guidance on an appropriate Base support program and help reaching initial testers would be useful. If a financial grant is appropriate, I would prepare a specific budget tied to agreed deliverables. No amount is requested or committed in this draft.

## Before any application

- Confirm that the program is open and that this educational NFT/governance project fits its current categories.
- Review the actual form and requirements; do not assume Builder Code registration guarantees eligibility.
- Complete or clearly disclose remaining tests, prepare the walkthrough and verify any requested usage metrics.
- Agree on scope, timeline and budget with the builder before making commitments.

The contracts are not professionally audited. This overview makes no claim of grant approval or guaranteed rewards. No grant application has been submitted as part of this preparation.
