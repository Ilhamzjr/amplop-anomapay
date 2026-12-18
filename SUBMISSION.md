# Submission — BNB Chain Privacy Hackathon (AnomaPay track)

- **Project:** Amplop — Private Gifting & Payroll for AnomaPay
- **Tagline:** Send a gift, not your financial history.
- **Live app:** https://ilhamzjr.github.io/amplop-anomapay/
- **Codebase:** https://github.com/Ilhamzjr/amplop-anomapay
- **Pitch:** https://ilhamzjr.github.io/amplop-anomapay/pitch.html

## Description

On a public chain, every gift, tip, THR/red envelope, donation and salary payment permanently reveals who paid whom and how much. Amplop (Indonesian for "envelope") turns an AnomaPay Pay Address into a shareable private-gifting and payroll link for BNB Chain.

Features: private gift cards with QR + WhatsApp/Telegram sharing; local Pay Address validation from the documented 135-byte Base64URL + CRC32 format (catches typos before money moves, demo mode needs no wallet); a private payroll planner with per-person validation, totals, CSV export and batch card links; and plain-language privacy education comparing public vs shielded transfers, including viewing keys.

Privacy by design: no backend, analytics, cookies, accounts or custody. Card data lives only in the URL fragment, which browsers never send to a server. The actual private transfer — sender, recipient and amount shielded — happens inside AnomaPay. Built with zero capital: one static HTML file on GitHub Pages, total running cost $0.

## How AnomaPay is used

Recipients share their AnomaPay Pay Address; Amplop validates it and builds the card; senders pay privately inside AnomaPay; recipients check their shielded balance and withdraw to BNB Chain. Amplop is the friendly front door that brings non-technical users (gifting, THR, payroll, donations, community rewards, recurring allowances) into AnomaPay.
