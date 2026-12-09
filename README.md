# MPay Africa

**Low-cost money transfers across Africa, to any phone, network or country.**

**Live demo:** https://edgarmutungisa.github.io/mpay-africa/

**Author:** Mutungisa Edgar
**Version:** 0.1 prototype (December 2026)

> This is a working prototype for demonstrations, pitches and user testing. No real money moves. Exchange rates and fees are illustrative, not live.

## The problem

By the World Bank's Remittance Prices Worldwide data, Sub-Saharan Africa has long been the most expensive region in the world to send money to, with the cost of sending US$200 typically around 8%. The UN Sustainable Development Goals set a target below 3% by 2030 (target 10.c). Sending between African countries and between mobile money networks is often slow and expensive. The cost comes from exchange-rate markups, fees at both ends, pre-funding in each country, compliance and local taxes.

## What the prototype shows

The whole prototype is one self-contained `index.html`. Open it in any modern browser.

**1. Personal app**
- **Type any amount**, up to UGX 20,000,000 per transfer on a fully verified account (an illustrative limit). Quick picks go up to 5 million, plus "All my balance".
- **Carbon income**: farmers see carbon payments for their trees, link to the MitiCarbon calculator, and projects pay farmers from the Farmer payouts tab. Also in the USSD menu (option 5).
- Send to a **phone number**. The network is detected from the number where the prefix is well established, and the user can always change it.
- Send to an **email address or @username**. The receiver gets a claim link, and unclaimed money returns after 7 days.
- A **transparent quote** shows the fee, the exchange rate, the total paid and the exact amount received, next to the typical cost of sending to the region.
- **Pay from** the MPay balance, mobile money or a card. The card cost is shown separately.
- A **PIN confirmation** step, a receipt with a reference, and a downloadable receipt and statement.
- **Request money** and **split a bill**, using payment links.
- **Bills and school fees**, including across borders.
- **Savings groups**: a shared wallet, monthly contributions, a group record every member can see, and rotating payouts.

**2. Feature phone (USSD)**
- An interactive simulation of a USSD menu for basic phones.
- Covers sending within Uganda and to another country, checking the balance and paying a bill.
- Shares the same wallet and prices as the app. The code `*123#` is a stand-in.

**3. Farmer payouts (for carbon projects)**
- Enter the carbon income and the farmers' share. MPay splits it by each farmer's credits and pays every farmer on their own network.
- It produces a payout report (CSV) with a reference for every payment.
- Designed to work with the [MitiCarbon calculator](https://edgarmutungisa.github.io/africa-carbon-calculator/).

**4. How it works**
- Where the cost goes, how MPay connects to existing networks, the licensing path, the roadmap and sources.

## Pricing in the prototype

| Transfer | Fee |
|---|---|
| Within Uganda | 0.5% (minimum UGX 200) |
| To another country | 1.5% (minimum UGX 500); aim to fall towards 1% as volume lowers partner costs |
| Paying by card | plus 2.5% card cost |
| Savings group contributions | free |
| Farmer payouts | 0.5% per payout, paid by the project |

These are design targets to be tested with partners, not final prices.

## Countries in the demo

Uganda, Kenya, Tanzania, Rwanda, Zambia, Ghana, Nigeria, Senegal, Côte d'Ivoire and South Africa. Exchange rates are fixed illustrative values per US dollar.

## How it would work for real

MPay does not build its own payment network. It connects to licensed companies that already link Africa's mobile money networks and banks, and later to the Pan-African Payment and Settlement System (PAPSS). MPay is the front door: the app, the USSD menu, the quote and the customer relationship.

**Licensing path**
1. Register the company in Uganda, with anti-money-laundering, data protection and complaints policies.
2. Launch under a licensed partner's licence.
3. Apply for a Bank of Uganda licence under the National Payment Systems Act, 2020, and register with the Personal Data Protection Office under the Data Protection and Privacy Act, 2019.
4. Add countries one at a time, starting with Kenya.

**Roadmap**
- **Now:** this prototype. Next, connection to the MTN MoMo and Safaricom Daraja developer test systems.
- **Phase 2:** a Uganda to Kenya pilot through a licensed partner.
- **Phase 3:** Rwanda and Tanzania, merchant payment links, then West and Southern Africa.

## Business documents

- `docs/MPay-Africa-financial-model.xlsx`: five-year financial model with assumptions, projections, unit economics and sensitivity. Change the blue inputs on the Assumptions sheet and everything else recalculates.

## Privacy

The prototype stores its demo data only in the browser on the user's device (`localStorage`). It sends nothing to any server. Sample names and phone numbers are invented.

---

© 2026 Mutungisa Edgar. All rights reserved.
