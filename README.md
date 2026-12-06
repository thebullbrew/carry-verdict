# The Carry Verdict

![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/carry-verdict/

## What it does

A buyer asks you to be the bank. This judge prices that request honestly. It compares two roads to the same balloon day:

- **Sell clean** — pay the selling costs, pay tax on the whole gain in year one, invest what's left at your real reinvestment return.
- **Carry the paper** — take the down payment, collect the monthly payment (interest taxed as ordinary income, principal's gain taxed only as it arrives, the installment-sale way), collect the balloon — with the buyer's default risk priced in as an expected drag: payments to the midpoint, then a discounted recovery on the balance.

The verdict comes back as a wax-seal call — **CARRY IT**, **TAKE THE CASH**, **CLOSE CALL**, or **THIN SKIN** (the override that fires when the down payment is under 10% or default odds run hot, no matter how pretty the spreadsheet looks). You also get the monthly payment, the balloon, the interest you'd earn, a **break-even note rate solver** (the lowest rate at which carrying still wins), an itemised ledger, a note-rate sensitivity table, and saveable cases.

## The method

Both roads spend the same years and end on the same day. Every dollar on the carry road is taxed when it actually arrives and reinvested at the same return the cash road earns — no mattress money, no free lunch for either side. Default is not a footnote: it is an expected-value branch with its own payment stream and recovery, blended by the odds you set. If the note only wins at a rate the buyer would never accept, the sensitivity table shows you exactly where the negotiation lives.

## How to run

Open `docs/index.html` in any browser — it works from `file://`, offline (PWA shell included), and on any static host. No backend, no accounts, no data leaves the device; saved cases live in localStorage.

---
A Bull Brew daily tool — one useful finance or real-estate tool, every day.
