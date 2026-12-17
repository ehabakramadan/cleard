# Egypt Resale Escrow Ecosystem: Initial Concept

*Working name: **Amaan Resale Rail** (أمان). One state-backed digital transaction in which buyer, seller, broker, bank, developer, the Tax Authority (ETA) and the Real Estate Registry each get what they are owed, automatically.*

Built on the global research in [resale_escrow_research.md](file:///Users/ehabramadan/.gemini/antigravity/brain/c5f831ba-510b-4d46-b532-8ac7abe6b103/resale_escrow_research.md).

---

## 1. The idea in one line
**No money moves directly between people.** Every payment goes into a CBE-supervised bank escrow account. The account releases money only when each condition is digitally confirmed: title or transfer done, tax paid, commission earned.

## 2. Best practices borrowed from each market

| From | What we take |
|---|---|
| **Dubai (DLD)** | One government-backed digital system; verified listings with a permit/QR code (like Madhmoun / Trakheesi); instant e-title; national digital ID signing (UAE Pass becomes Egypt's digital ID / Digital Egypt) |
| **Saudi Arabia (REGA + ZATCA)** | **Registered brokerage contract** with a default commission set by law; licensed brokers only; **tax must be cleared before transfer** |
| **France (notaire)** | A trusted closing agent **withholds the seller's tax from the price** and pays the treasury automatically |
| **US (escrow/title)** | Neutral escrow holds the deposit; one closing statement pays everyone (seller, both brokers, taxes) in a single step |
| **Denmark / Netherlands** | Funds are blocked until the registry confirms the transfer with no remarks; the bank guarantees the buyer's payment |
| **Norway** | Broker settlement runs through a regulated account, so the **broker is paid automatically after registration** |

**What Amaan adds that exists nowhere:** commission escrowed from **both** sides upfront, plus automatic tax withholding, plus title confirmation, all in **one** state-sanctioned transaction.

## 3. The parties and what each gets

| Party | Role | What they gain |
|---|---|---|
| **Seller** | Lists the unit, signs digitally | Guaranteed payment; no bounced cheques; fast close |
| **Buyer** | Reserves, pays into escrow | Guaranteed unit / title or a full refund; no fake-POA or double-sale fraud |
| **Broker** (GOEIC-registered) | Registered brokerage contract | **Guaranteed commission**; no bypass |
| **Partner bank** (escrow agent) | Holds and releases funds | Deposits, fees, new customers |
| **Developer** | Confirms ownership, issues the NOC and contract transfer (*tanazul*) | Transfer fees collected automatically; clean records |
| **ETA** | Receives the 2.5% disposal tax | **100% collection** on the true declared price |
| **Real Estate Registry (MoJ)** | Registers the transfer | More formal registrations; less informal trading |
| **CBE / FRA** | Supervision | AML traceability; formalised cash flows |

## 4. How a resale works

```mermaid
sequenceDiagram
    participant S as Seller
    participant P as Amaan Platform
    participant D as Developer
    participant B as Buyer
    participant E as Bank Escrow
    participant T as ETA (Tax)
    participant R as Registry
    participant K as Broker
    S->>P: List unit (National ID + contract)
    P->>D: Verify ownership and payment status
    D-->>P: Ownership confirmed + NOC
    P-->>S: Verified Listing with QR code
    K->>P: Registered brokerage contract
    B->>E: Reservation + 2.5% buyer commission
    S->>E: 2.5% seller commission (or deducted at close)
    B->>E: Purchase price (cash or bank mortgage)
    P->>D: Request transfer (tanazul)
    D-->>P: Transfer completed
    P->>R: File registration (where registrable)
    R-->>P: Registration filed or confirmed
    E->>T: Pay 2.5% disposal tax (withheld from seller)
    T-->>P: QR tax clearance
    E->>K: Release 5% commission
    E->>S: Release seller net proceeds
    P-->>B: Digital title / transfer certificate
```

**Safeguards:**
- **Deadline / cancellation:** if the transfer doesn't happen by the agreed date, the escrow refunds automatically under the contract's rules (e.g. a defaulting buyer forfeits the reservation; a defaulting seller pays a penalty).
- **Disputes:** disputes go to a fast-track arbitration panel (or a mediation step under the Economic Courts).

## 5. Money flow: worked example (EGP 10,000,000 resale)

| Step | Buyer pays | Seller receives / pays | Destination |
|---|---|---|---|
| Purchase price into escrow | 10,000,000 | | Escrow |
| Buyer commission 2.5% | 250,000 | | Escrow → broker |
| Seller commission 2.5% | | −250,000 | Escrow → broker |
| Disposal tax 2.5% | | −250,000 | Escrow → ETA |
| Developer transfer fee (e.g. 1–5%, varies) | | per contract | Escrow → developer |
| **Seller net** | | **9,500,000** (before developer fee) | Escrow → seller |
| **Broker total** | | | **500,000 (5%)** |
| **State** | | | **250,000 guaranteed** |

> [!IMPORTANT]
> The market norm today is about 2.5% commission **in total**. The 2.5% + 2.5% model has to be justified by the guarantees. Optional pricing: **1.5% + 1.5%** with the platform fee included, or 2.5% from one side only.

## 6. Technology building blocks
- **Identity:** Egypt's digital ID / Digital Egypt e-signature (ITIDA-licensed e-signature providers).
- **Verified listing permit:** a unique property ID plus a QR code on every advert, which stops fake listings.
- **Developer API:** ownership, payment status, NOC and transfer, starting with the top 10 developers (most resale stock is in compounds).
- **Bank escrow API:** sub-accounts per deal, conditional release rules, instant payments (InstaPay / IPN).
- **ETA API:** calculate, pay and receive the QR clearance for the disposal tax. The existing ETA e-system is the base.
- **Registry API:** e-filing under Law 9/2022 and status checks.
- **Audit ledger:** every step time-stamped, so regulators get read-only dashboards. A permissioned blockchain is optional; a simple tamper-evident database is enough for phase 1.

## 7. Approvals and partners needed

| Authority | What we need from them |
|---|---|
| **CBE** | Approval of the bank escrow product; fintech sandbox entry (Law 194/2020) if the platform orchestrates payments |
| **ETA** | API access; ideally formal status as a **withholding/collection agent** for the disposal tax |
| **Ministry of Justice / Real Estate Registry** | E-filing integration; recognition of the digital sale contract |
| **Ministry of Housing / NUCA** | Endorsement; integration with new-city unit records |
| **GOEIC** | Broker registry verification |
| **FRA** | Only if adding mortgage financing, fractional ownership or funds |
| **Developers** | NOC/transfer API agreements (start with 2–3 anchor developers) |
| **Banks** | 1–2 anchor escrow banks (e.g. Banque Misr, NBE, CIB, AIB) |

## 8. Business model
- Platform fee taken from the commission (e.g. 20–30% of the broker's 5%) or a fixed fee per deal.
- Escrow interest share, subject to CBE rules.
- Premium services: unit valuation, title check, optional transaction insurance, mortgage referral.
- B2G: licensing the rail to the state or a Ministry of Housing portal.

## 9. Phased rollout

```mermaid
flowchart LR
    P1["Phase 1 (0–6 months): Pilot - 1 bank, 2–3 developers, contract-based escrow, platform pays the tax on the seller's behalf"] --> P2["Phase 2 (6–18 months): ETA + Registry APIs, CBE sandbox, verified listing QR"]
    P2 --> P3["Phase 3 (18–36 months): Regulation - registered brokerage contract by law, closing agent withholds tax, national rollout"]
```

**Phase 1 can start without new law.** It uses private contracts plus a bank escrow product plus developer cooperation (e.g. starting with resales in Selena's Veranda Sahl Hasheesh as the first live case).

## 10. Key risks and how to handle them

| Risk | How to handle it |
|---|---|
| Most units are unregistered | Use the developer transfer as the "title event"; add a guarantee fund or transaction insurance |
| Under-declared prices | Valuation benchmarks; incentives (faster transfer, a lower fee) for full declaration |
| Brokers and sellers avoid the 5% | Flexible commission split; brokers' commission guarantee as the selling point |
| Slow government integration | Start private, show data, then integrate |
| EGP devaluation during the escrow period | Short escrow windows; option of interest-bearing escrow |
| Licensing exposure for holding funds | **The bank holds the money, never the platform** |

## 11. The pitch to the state (one paragraph)
*"Amaan turns Egypt's informal resale market into a fully traceable digital transaction. The state collects 100% of the disposal tax on every resale, the CBE gains full anti-money-laundering visibility, brokers are formalised and protected, and citizens finally get a safe way to buy and sell property, without cash, fake powers of attorney or bounced cheques. It builds on systems Egypt already has (ETA e-tax, the Registry reforms under Law 9/2022, GOEIC broker registration, bank escrow) and on proven models from Dubai, Saudi Arabia, France and the US."*

---

**Next steps I can prepare:**
- A pitch deck for the CBE / Ministry of Housing.
- A one-page term sheet for an anchor bank.
- A clickable prototype of the platform flow.
