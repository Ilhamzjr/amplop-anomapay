# ✉️ Amplop — Private Gifting & Payroll for AnomaPay

**Send a gift, not your financial history.**

Amplop turns an AnomaPay Pay Address into a shareable private-gifting and payroll link for BNB Chain. Built for the **BNB Chain Privacy Hackathon — AnomaPay track** ($10,000), with **zero capital**: one static HTML file, free GitHub Pages hosting, no backend, no accounts, no custody, no private keys.

- 🌐 Live app: https://ilhamzjr.github.io/amplop-anomapay/
- 🔐 Settlement: [AnomaPay](https://anomapay.app/) (shielded pool on BNB Chain)
- 📚 Docs: https://docs.anoma.net/anoma-pay-introduction

## The problem

On a public chain, every gift, tip, THR/red envelope, donation and salary payment permanently reveals who paid whom and how much. People avoid onchain gifting and payroll for exactly this reason — or leak sensitive information when they don't.

## What Amplop does

1. **Private gift cards** — enter the recipient's AnomaPay Pay Address, amount, token, occasion (gift, THR, birthday, donation, reward, recurring allowance) and a message. Amplop generates a shareable card link + QR code for WhatsApp/Telegram.
2. **Pay Address validation** — implemented from the documented format: 135 bytes Base64URL (33+33+33-byte public keys + 32-byte nullifier commitment + 4-byte CRC32). Length and CRC32 checksum are verified locally, catching typos before money moves. A demo-address generator lets anyone test the flow with no wallet and no funds.
3. **Private payroll planner** — add a whole team, validate every Pay Address, see totals, export CSV, and generate one private card link per person. Amounts never leave the browser tab.
4. **Privacy education** — a plain-language comparison of public transfers vs. AnomaPay shielded transfers, including viewing keys for selective compliance.

## Privacy by design

- Card data lives only in the URL **fragment** (`#gift=...`), which browsers never send to any server — not even GitHub Pages.
- No backend, analytics, cookies or sign-up.
- Amplop never holds funds and never asks for private keys. The actual private transfer (sender, recipient and amount shielded) happens inside AnomaPay.
- Honest limit: anyone holding a card link can read the card (not the funds), so share it privately — like cash in an envelope. *Amplop* is Indonesian for "envelope".

## How to use

1. Recipient shares their Pay Address from AnomaPay.
2. Sender creates an Amplop card and shares the link privately.
3. Sender opens AnomaPay and sends privately to that Pay Address.
4. Recipient opens the card, checks their shielded balance, and withdraws to BNB Chain anytime.

## Tech

Single-file vanilla HTML/CSS/JS (`index.html`), QR via `qrcode-generator` CDN, hosted on GitHub Pages. Total running cost: **$0**.

## Roadmap

- Deep-link prefill into the AnomaPay send flow
- In-browser Pay Address generation with `@anomaorg/anoma-app-sdk`
- Telegram mini-app + scheduled recurring reminders
- Viewing-key receipt sharing for payroll audits

## Disclaimer

Hackathon project, not affiliated with Anoma or BNB Chain. Demo addresses are format examples only — never send funds to them. Always verify addresses inside AnomaPay before sending.
