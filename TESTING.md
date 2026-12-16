# Base Builder DApp — external testing

Prepared 15 December 2026 · Updated 16 December 2026. Includes the test plan and one external feedback report.

I am collecting feedback on whether my educational Base DApp is understandable and usable. A first review takes about five minutes and does not require a wallet or a transaction.

[Open the DApp](https://my-base-smart-contracts.vercel.app/) · [Demo video](https://github.com/gingi1/My-Base-Smart-Contracts/releases/tag/demo-2026-12-14) · [Project overview](GRANT_OVERVIEW.md)

## Five-minute review without a wallet

1. Open the DApp without connecting a wallet. Is its purpose clear?
2. Find the Onchain Activity Center. Note whether it shows events, an empty state or a useful error message. An empty recent block range is not by itself a failure.
3. Click Refresh Activity, then Load Older Activity. Note the displayed block ranges and any confusing feedback.
4. If an event appears, open its BaseScan link and check that it leads to the expected transaction.
5. On a phone or narrow browser window, check for clipped text, horizontal overflow and buttons that are difficult to use.
6. Use Tab and Enter to navigate the activity controls. Note missing focus indicators or controls you cannot reach.
7. Write one thing that was clear, one confusing point and one improvement you would find useful.

## Optional wallet review

Only connect a wallet if you want to inspect the connected interface. Check that the account and Base Mainnet status are understandable and that NFT information can be loaded. Connecting is sufficient for this review. Minting, level-ups, proposal creation and voting are not required; they are onchain actions and may incur network fees. Never share a seed phrase or private key. The contracts are not professionally audited.

## Feedback template

Open an [issue](https://github.com/gingi1/My-Base-Smart-Contracts/issues) titled `Tester feedback: short description`, or send notes to the builder through an existing contact channel. Remove personal information from screenshots before posting publicly.

```text
Date:
Device and browser:
Wallet connected: no / yes (address not required)
Task attempted:
Steps to reproduce:
Expected result:
Actual result and exact error, if any:
Clear part:
Confusing part:
Suggested improvement:
Screenshot, if useful and redacted:
```

## Recording results

Keep builder tests separate from independent participant feedback. Record the date, actual participant count, issue links and changes made. Page visits, wallet connections and builder-operated transactions should not be reported as independent adoption.

## External review 1 — 16 December 2026

One external participant with little blockchain experience reviewed the app. This record is based on the builder's summary of the participant's voice message and three supplied screenshots of linked projects. The voice recording was not directly transcribed or independently reviewed. Personal identifiers and the original private recording/screenshots are not published here.

| Finding | Evidence and limits | Follow-up |
| --- | --- | --- |
| Purpose unclear | The participant recognized NFT minting on Base but honestly said he did not fully understand the project. | Reworded the introduction to identify it as a personal learning project and explain digital collectibles and voting. |
| Fees misunderstood | The participant understood fees as absent or very low. | Explicitly distinguished free activity browsing from actions requiring variable ETH network fees displayed in the wallet before confirmation. |
| Described steps reportedly worked | General positive report relayed by the builder; no step-by-step results or transaction hashes supplied. | Do not mark wallet actions, minting, voting, mobile or keyboard tests as passed from this report alone. |
| Companion links opened | Screenshots show the Base Network Monitor, Luisli Gold dashboard and Tool Loan repository in desktop Chrome on macOS. | Tool Loan is source/demo documentation rather than a directly hosted app. |
| Wallet warning on Luisli Gold | A screenshot shows Coinbase Wallet warning that the companion site may be unsafe. This concerns the separate Luisli Gold project; the cause is unresolved. | Investigate the warning before further wallet testing on that project. Do not instruct testers to bypass it. |

Implemented response: the DApp introduction was clarified in [commit b29f82d](https://github.com/gingi1/My-Base-Smart-Contracts/commit/b29f82d32b9e3fe3c2723a0717ac9f52bab9a830). A follow-up comprehension check is still pending. This is one qualitative usability review, not evidence of broader adoption.

The full published video still needs review. The confirmed Builder Code level-up transaction and the remaining attribution checks are documented in [BUILDER_CODE.md](BUILDER_CODE.md).
