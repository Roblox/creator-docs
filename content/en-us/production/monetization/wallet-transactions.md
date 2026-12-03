---
title: Wallet transactions and analytics
description: Track payouts, sales, and transfers, look up player purchases, and download your financial records in Creator Hub.
---

The **Transactions** and **Analytics** pages in Creator Hub show where your [Roblox Wallet](./wallet.md) earnings come from and where they're transferred to. Use these pages to check a payout, look up a player's purchase, follow trends in your income, and download records for your taxes and bookkeeping.

Payment services for US customers are provided by Airwallex US, LLC, a licensed money transmitter in most states (NMLS #1928093). License and complaint filing information is available on the [Airwallex website](https://www.airwallex.com/en-us/state-licenses).

## Transactions page

The **Transactions** page in **Finances** ⟩ **Transactions** has a tab for each kind of transaction:

- **Wallet**: Every USD transaction in your Roblox Wallet, such as payouts, transfers, and Robux purchases. This tab only appears if you have a Wallet.
- **Robux**: Every Robux transaction for your items, such as sales of passes, developer products, and avatar items. This tab is available to all creators, with or without a Wallet.
- **External transactions**: Sales made in local currency, such as Creator Store sales and paid access in local currency.

Each tab has its own URL, and your filters are saved in the URL, so you can bookmark a view and come back to it. Your transaction history includes transactions from before you opened a Wallet.

<img src="../../assets/monetization/wallet/transactions-page.png" width="100%" alt="Transactions page in Creator Hub showing the Wallet, Robux, and External transactions tabs" />

### Transaction status

Every transaction shows its status in the **Status** column, including completed ones. Click a transaction to see its full details, such as the date it was issued and, for Wallet transactions, the date it was paid.

{/* TODO: Insert the transaction status table from the source Doc once its
cell content is available; the source table didn't carry over as structured
data. */}

### Wallet tab information

Totals at the top of the **Wallet** tab show your total incoming, total outgoing, and number of transactions for the selected dates.

{/* TODO: Insert the per-transaction characteristics table for the Wallet
tab from the source Doc once its cell content is available. */}

### Robux tab information

Totals at the top of the **Robux** tab show your total revenue, total expenses, number of transactions, and number of pending transactions for the selected dates. Totals don't appear when the date range is longer than one year.

{/* TODO: Insert the per-transaction characteristics table for the Robux tab
from the source Doc once its cell content is available. */}

## Trace a payout to its sales

Each payout links to the sales that it includes.

1. In Creator Hub, go to **Finances** ⟩ **Transactions**.
2. Select the **Wallet** tab.
3. Find the payout from Roblox that you want to check.
4. Click **View all** in the **Payout Sources** section. The **Robux** tab opens, filtered to the sales in that payout.

To go the other way, click the date in the **Payout** column of any sale on the **Robux** tab. The **Wallet** tab opens to that payout.

## Look up a player's purchase

When a player contacts you about a purchase, find it on the **Robux** tab.

1. In Creator Hub, go to **Finances** ⟩ **Transactions**.
2. Select the **Robux** tab.
3. In the **Filter By** bar, search for the player's user ID.
4. Check the **Date**, **Item**, **Amount**, and **Status** of the purchase.
5. If you need help from Roblox Support, include the **Transaction ID**.

<img src="../../assets/monetization/wallet/robux-tab-filtered-by-user-id.png" width="100%" alt="Robux tab filtered by a player's user ID in the Filter By bar" />

## Filter and sort transactions

Use filters to narrow a long list of transactions. You can sort transactions by **Date** or **Amount**, in either direction.

{/* TODO: Insert the full list of available filters from the source Doc once
it's available. */}

## Download your transactions

Download the **Wallet** or **Robux** tab as a CSV file for your records or your own analysis.

1. In Creator Hub, go to **Finances** ⟩ **Transactions**.
2. Select the **Wallet** or **Robux** tab.
3. Click **Download**.
4. Choose a date range, or select **All time**.
5. Click **Confirm**.

<Alert severity="info">
If the file takes more than a few seconds to prepare, Roblox emails you a link when it's ready. Sign in to Creator Hub to open the link.
</Alert>

## Wallet analytics

The **Analytics** page in **Finances** ⟩ **Analytics** turns your Wallet transactions into charts, so you can see how your earnings are doing at a glance:

<img src="../../assets/monetization/wallet/wallet-analytics.png" width="100%" alt="Wallet analytics page showing key numbers, cash flow, outgoings, and balance over time charts" />

- **Key numbers**: Your current balance, total income, total outgoings, and net income for the selected time range.
- **Cash flow**: Your income and outgoing transactions over time.
- **Outgoings**: Money that left your Wallet over time, such as transfers and Robux purchases.
- **Balance over time**: Your Wallet balance each day.

Choose a preset time range or set custom start and end dates. Data for the current day is an estimate until the day ends. Data for earlier days is final. Analytics use Coordinated Universal Time (UTC).

The **Overview** page also shows a cash flow chart and your 10 most recent incoming and outgoing transactions.

For how to use these numbers to plan ahead, see [Manage your creator cash flow](./wallet-cash-flow.md).

## FAQ

<BaseAccordion>
<AccordionSummary>
<Typography variant='buttonLarge'>Why doesn't my income match my sales for the same day?</Typography>
</AccordionSummary>
<AccordionDetails>
Purchases are recorded when they happen, but earnings are paid to your Wallet only after they clear a hold. Holds can last up to 30 days, though earnings from a purchase might be held longer for review.

Roblox might cancel earnings from a purchase if it identifies a policy violation related to that purchase. Separately, account moderation might suspend your ability to earn, extend holds on pending earnings, or, in some cases, forfeit pending earnings.

Your income for a day reflects sales that cleared their holds that day.
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant='buttonLarge'>Why do today's numbers change?</Typography>
</AccordionSummary>
<AccordionDetails>
Data for the current day is an estimate until the day ends in UTC. After that, the numbers are final.
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant='buttonLarge'>Can I see sales from before I opened a Wallet?</Typography>
</AccordionSummary>
<AccordionDetails>
Yes. The **Robux** tab shows your sales history, including sales from before you opened a Wallet.
</AccordionDetails>
</BaseAccordion>
