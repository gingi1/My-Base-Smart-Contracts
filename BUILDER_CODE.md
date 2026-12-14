# Builder Code integration and verification

## Registration

On 14 December 2026 I registered **Base Builder DApp** in the Base Dashboard and integrated its assigned Builder Code into my frontend.

- Builder Code: **bc_89r3uyji**
- ERC-8021 data suffix: `0x62635f3839723375796a690b0080218021802180218021802180218021`
- Live application: https://my-base-smart-contracts.vercel.app/
- Implementation commit: [8b29872](https://github.com/gingi1/My-Base-Smart-Contracts/commit/8b298721d632007402b8fe722f287cc8ef3b38f3)
- Official integration reference: https://docs.base.org/base-chain/quickstart/builder-codes

## Implementation

The shared builderTransaction helper in index.html uses ethers v5 populateTransaction to construct the contract call and appends the dashboard-issued suffix with ethers.utils.hexConcat. The simulation uses provider.call with the connected account and the same suffixed calldata. Submission uses signer.sendTransaction, allowing gas estimation for that calldata.

All four write actions use this helper for both simulation and submission: mint, levelUp, createProposal and vote. Existing network/account checks, wallet confirmation, transaction links and receipt handling remain in place. No contract redeployment was performed.

## First confirmed attribution

On 14 December 2026 I submitted a Level Up NFT action from my connected builder wallet. BaseScan showed Success. The Base Dashboard transaction checker then displayed **Attributed to Base Builder DApp** and detected **bc_89r3uyji**. The transaction also appeared under Recent attributed transactions.

[View the verified transaction on BaseScan](https://basescan.org/tx/0x27ae17f6c235ece909dd14437121510a91cb0a850f40495a57c6693a6631097b)

| Field | Value |
| --- | --- |
| Network | Base Mainnet |
| Transaction | 0x27ae17f6c235ece909dd14437121510a91cb0a850f40495a57c6693a6631097b |
| Block shown by BaseScan | 70319040 |
| Timestamp shown by BaseScan | 2026-12-14 13:16:23 UTC |
| Destination NFT contract | 0x94c3896d45a64bc87ec903a42b83798d76434acf |
| Builder Code detected | bc_89r3uyji |

## Verification scope and remaining checks

- Confirmed: registration, frontend integration committed to GitHub, deployed source contains the helper and assigned suffix, initial live page loaded without captured browser errors.
- Confirmed onchain: one successful NFT level-up transaction attributed to this application by the Base Dashboard.
- Static inspection: mint, proposal creation and voting route through the same helper. Separate onchain attribution tests for these three actions have not yet been performed.
- This check does not demonstrate external user adoption, trading volume, grant approval or reward eligibility. No grant application was submitted as part of this verification.

## Related public analytics project

I also maintain the [Base Network Monitor](https://guenterwiestner.com/base-network-monitor/) with [public WordPress plugin source and verification notes](https://github.com/gingi1/base-network-monitor). It reads public network and USDC-supply data; it does not submit user transactions and uses no Builder Code for its read-only requests.
