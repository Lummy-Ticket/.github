<div align="center">

<img src="./logo.svg" alt="Lummy" width="300">

**Buyer protection for resale tickets, starting with concerts in Indonesia.**

The buyer pays by QRIS in rupiah, the money is held until 48 hours after the show, and every ticket is checked before it goes on sale.
Sign in with email: no wallet, no crypto. The beta runs in test mode, so no real money moves yet.

[<kbd> <br> Live site &nbsp;→ <br> </kbd>](https://lummy.id)
&nbsp;
[<kbd> <br> Try a demo account &nbsp;→ <br> </kbd>](https://lummy.id/login#demo)
&nbsp;
[<kbd> <br> How it works &nbsp;→ <br> </kbd>](https://lummy.id/how-it-works)
&nbsp;
[<kbd> <br> Code &nbsp;→ <br> </kbd>](https://github.com/Lummy-Ticket/lummy)

<br>

<a href="https://lummy.id"><img src="./hero.jpg" alt="Buy resale tickets without the fear" width="860"></a>

<br>

![Stage: Pre-seed](./badges/stage.svg)
![Jakarta, Indonesia](./badges/location.svg)

</div>

---

## The problem

Buyers pay first, then get ghosted, handed a fake ticket, or one that has already been scanned. Deals happen in WhatsApp groups and X replies with nobody in the middle. After Coldplay's 2023 show in Jakarta, ticket-fraud victims reported losses of up to Rp1.3 billion to the police ([Kompas TV](https://www.kompas.tv/nasional/461179/korban-penipuan-tiket-konser-coldplay-lapor-polisi-kerugian-hingga-rp1-3-miliar)), and the trade ministry questioned the promoter over consumer ticket complaints ([Bisnis.com](https://ekonomi.bisnis.com/read/20231203/12/1720382/kemendag-cecar-promotor-soal-aduan-tiket-konser-coldplay-rugikan-konsumen)).

Many Indonesian tickets are also **name-locked**. At the gate, the QR is exchanged for a wristband against a government ID, so a ticket cannot simply change hands. Where the organiser allows a transfer, it takes a letter of authorisation signed over a stamp duty seal (meterai) and a copy of the seller's ID, and today people put that together by hand in a group chat. That paperwork is part of why resale stays in chats, and part of what a trusted middle can take off people's hands.

## How it works

### The money

```mermaid
flowchart LR
    S["Seller uploads<br/>the ticket PDF"] --> C["Checked<br/>barcodes, PDF structure,<br/>printed details"]
    C --> P["Buyer pays<br/>QRIS, email login"]
    P --> E["Money held until<br/>48 h after the show"]
    E --> Q{"Claim<br/>with proof?"}
    Q -->|"no"| R["Seller<br/>paid"]
    Q -->|"yes"| D["A person<br/>decides"]
    D --> F["Refund or<br/>payout"]
```

The seller is only paid after the show, so there is nothing to take and disappear with. If no claim stands within 48 hours of the show ending, the payout happens on its own. A buyer turned away at the gate with proof gets the money back, and a seller whose ticket fails loses the sale, and the ruling records a 40% penalty, so selling a bad ticket never pays. Until real money moves, that penalty is recorded, not collected. Resale is capped at 150% of face value, lower where the organiser's terms say so.

Crypto may not be used as payment in Indonesia, so buyers pay rupiah by QRIS, from any banking or e-wallet app, through Xendit, a licensed payment provider, and the ticket price is held until the show is over.

### The tickets

Every listing is checked before it goes on sale:

- **Barcodes.** Every barcode in the PDF is read, normalised and hashed with a secret key, then matched against every listing. A barcode already sold on Lummy is blocked outright.
- **PDF structure.** Forensics look for signs of editing, such as the trace a PDF editor leaves. A flagged ticket waits for a person: the score is a signal for a human, not a verdict.
- **Printed details.** Claude, Anthropic's model, reads the ticket's text after names, numbers and codes are taken out. It fills in the show and category, and reads the ticket again at publish to cross-check what the seller entered.
- **Handover papers.** For shows that check names, the buyer and the seller each download a draft letter of authorisation filled in from the order. The seller signs it over a paper stamp; e-signature and e-stamp through a licensed provider come later.

> [!NOTE]
> What we do not claim: the checks catch duplicates and edits, not every cleanly made fake. Without the organiser's own data, our promise is that **your money comes back**, not that you are guaranteed entry. Payments run in Xendit's test mode until the provider has verified our company.

## Why now

- **Live events are booming** in Indonesia post-2023, with K-pop tours and international festivals entering the market.
- **QRIS is everywhere**, so a mainstream payment rail exists that needs no crypto on-ramp.
- **Indonesia's data-protection law (UU PDP)** is pushing the market away from photocopied IDs and toward verified identity.

## How we got here

- **2025.** Our first ticketing build was fully on-chain, made in a hackathon and an incubator in the Lisk ecosystem. It taught us what an ordinary fan will not do for a ticket: install a wallet, buy gas, approve pop-ups.
- **Early 2026.** We pivoted to rupiah by QRIS and an email sign-in, and narrowed from ticketing in general to resale, the sale where a buyer and a stranger have nobody in the middle. Behind it, a public contract held the money or kept its record.
- **July 2026.** The first commit of Lummy as it is today. We started with concerts because that is where the fraud we kept hearing about happens: around one Coldplay show in Jakarta in 2023, police recorded 400 victims of ticket fraud (Polres Metro Jakarta Pusat, as reported by JPNN). Other kinds of events can follow.
- **October 2026.** Arbitrum Founder House, Singapore: a USDC checkout for shows abroad, on testnet ([demo](https://youtu.be/090tOYfTQ4I), [pitch](https://youtu.be/DeOXEoOJfJ4)). We were not a finalist.
- **November 2026.** NEAR HACKATHON: paying from any chain through NEAR Intents into an escrow on Arbitrum One, and a ticket check read in NEAR AI's TEE with a receipt anyone can verify ([that work](https://github.com/Lummy-Ticket/lummy/compare/pre-hackathon...hackathon-submission)). It did not place. The same month we registered our company, PT Lummy Ticket Indonesia.
- **December 2026.** We took the chain out of the product. Fans in Indonesia pay in rupiah and never saw the contracts, so the beta runs on QRIS alone. The on-chain version, contracts and tests included, is archived at the tag [`archive/web3-2026-12`](https://github.com/Lummy-Ticket/lummy/tree/archive/web3-2026-12).

## Where we are (December 2026)

- **Live at [lummy.id](https://lummy.id):** email sign-in, and demo accounts to try every role without signing up; buyer, seller and staff flows on a real database; claims with photo evidence the server reads; gate passes a door scanner can check (no organiser uses them yet); cancelled and postponed shows; English and Indonesian.
- **Code at [Lummy-Ticket/lummy](https://github.com/Lummy-Ticket/lummy):** the app and the database schema, mirrored from our working repository with their full history.
- **Real ticket PDFs** have been checked since 1 October and read by Claude since 20 October.
- **QRIS through Xendit** in test mode since 8 October. Real money waits for the provider's verification of our company.
- **Beta from 7 December:** testers buy and sell on lummy.id with test payments, and the service fee is free during the beta.
- **Next:** transactions with real money once Xendit is live, then a public launch planned for late January 2027. No users or revenue yet.

## Stack

| Layer | What we build with |
|---|---|
| **App** | Next.js and TypeScript on Vercel. Supabase for Postgres, auth, storage, and row-level security |
| **Ticket checks** | Barcode decoding with keyed-hash dedup, PDF structure forensics, and Claude reading the printed details after personal data is taken out |
| **Money** | QRIS through Xendit, a licensed payment provider |
| **Identity** | Planned: e-KYC, e-signature, and e-stamp through a licensed Indonesian provider (PSrE), so raw ID images never sit with us |
| **Archived** | Solidity and Foundry on Arbitrum, Circle USDC, NEAR Intents and NEAR AI, at [`archive/web3-2026-12`](https://github.com/Lummy-Ticket/lummy/tree/archive/web3-2026-12) |

## Team

Zahra Sasongko, CEO · [LinkedIn](https://www.linkedin.com/in/zara-sasongko-a08292271/)

Luthfi Hadi, CTO · [@luthfidi](https://github.com/luthfidi) · [LinkedIn](https://linkedin.com/in/luthfi-hadi)

Joanita Timbin Panggalo, COO · [LinkedIn](https://www.linkedin.com/in/joanitatimbin/)

<sub>Jakarta, Indonesia · team@lummy.id · [Instagram](https://instagram.com/lummy.magazine) · [X](https://x.com/lummy_ticket) · [LinkedIn](https://linkedin.com/company/lummy-ticket)</sub>
