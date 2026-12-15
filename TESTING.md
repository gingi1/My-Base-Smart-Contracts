# Base Builder DApp — external testing

Prepared 15 December 2026. This is a test plan, not a record of completed external tests.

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

No external tester results have been entered in this document. Keep builder tests separate from independent participant feedback. Record the date, actual participant count, issue links and changes made. Page visits, wallet connections and builder-operated transactions should not be reported as independent adoption.

The full published video still needs review. The confirmed Builder Code level-up transaction and the remaining attribution checks are documented in [BUILDER_CODE.md](BUILDER_CODE.md).
