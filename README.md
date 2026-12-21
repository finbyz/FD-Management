# FD Management for ERPNext

Record bank fixed deposits in ERPNext and post the journal entries for placement, maturity and renewal automatically.

FD Management is a small open-source Frappe app for companies that keep surplus cash in bank fixed deposits and run their books in ERPNext. Without it, the accountant has to remember three separate journal entries for every deposit: when the money leaves the bank account, when the deposit matures, and each time it is renewed. The app adds one document, **Fixed Deposit**. You record the deposit once and the app posts the right Journal Entry at each stage, with a link back to it on the deposit.

- Full guide: [FD Management for ERPNext](https://finbyz.tech/erpnext/apps/fd-management-erpnext)
- Frappe Cloud Marketplace: [fd_management](https://cloud.frappe.io/marketplace/apps/fd_management)
- Video walk-through: [How to manage fixed deposits in ERPNext](https://youtu.be/hZTaBWUbmf0)

[![How to manage fixed deposits in ERPNext](https://user-images.githubusercontent.com/18363620/237381063-2eba167f-57f6-4ffb-96fd-e8f2e637d454.png)](https://youtu.be/hZTaBWUbmf0)

## What the app adds

- **Fixed Deposit doctype** (submittable, named `FD.#####`) with FD Number, Company, Posting Date, Bank Account, FD Account, Interest Account, FD Start Date, Maturity Date, FD Amount and Maturity Amount.
- **Journal Entry on submit.** Debit the FD Account and credit the Bank Account for the FD amount. The entry number is saved in Reference JV.
- **Journal Entry on maturity.** Debit the Bank Account for the matured amount, credit the FD Account for the principal and credit the Interest Account for the interest. The status changes to Matured and the entry is saved in Matured JV.
- **Renewal.** The app creates and submits a new Fixed Deposit linked to the old one through Previous FD, with the same FD number and accounts. Its Journal Entry debits the FD Account for the renewal amount, credits the FD Account for the old principal and credits the Interest Account for the renewal interest. The old deposit moves to Renewed.
- **Checks.** The maturity amount cannot be lower than the FD amount, the maturity date must be after the start date, a renewal must end after the current maturity date, and a deposit cannot be marked matured and renewed at the same time.
- **Account filters.** Bank, FD and Interest Account only offer ledger (non-group) accounts of the selected company.
- **List view status** in colour: Running, Matured and Renewed.
- **Cancelling.** Cancelling the maturity Journal Entry puts the deposit back to Running. Cancelling the deposit's first Journal Entry cancels the Fixed Deposit with it.

## Supported versions

| ERPNext / Frappe | Branch |
| --- | --- |
| Version 16 | `version-16` |
| Version 15 | `version-15` |
| Version 14 | `version-14` |

The `main` branch holds the original 2023 code; install from the branch that matches your bench.

## Installation

```bash
cd ~/frappe-bench
bench get-app https://github.com/finbyz/FD-Management --branch version-16
bench --site your-site.local install-app fd_management
```

Use `--branch version-15` or `--branch version-14` on an older bench. The app needs ERPNext. On Frappe Cloud, add the app from the Marketplace listing.

## Set-up and first use

1. In the Chart of Accounts, create or pick an asset ledger for fixed deposits (for example "Fixed Deposits") and an income ledger for FD interest.
2. Go to the Fixed Deposit list and click **Add Fixed Deposit**. Fill in the FD number, company, the three accounts, start date, maturity date, FD amount and maturity amount. Save and submit. The placement Journal Entry is created and linked.

![Creating a new fixed deposit](https://user-images.githubusercontent.com/18363620/237381812-d2f70b5b-2c9b-4388-ac10-7c52fac2651d.gif)

**When the deposit matures:** open the submitted deposit and tick **Matured**. The Matured Amount is filled from the Maturity Amount and the interest is worked out as the difference. Change the amount if the bank paid something else, then click **Update**.

![Marking a fixed deposit as matured](https://user-images.githubusercontent.com/18363620/237382074-e801e593-7f64-4002-96f3-df2ea156118a.gif)

**When the deposit is renewed:** tick **Renewed**, check the Renewal Amount, enter the New Maturity Date and New Maturity Amount, and click **Update**. The new deposit and its Journal Entry are created for you.

![Renewing a fixed deposit](https://user-images.githubusercontent.com/18363620/237382730-f7f2c2f5-6592-4204-bb14-647a969079aa.gif)

## What it does not do

The app keeps the accounting right at placement, maturity and renewal. It does not accrue interest during the term (post year-end accruals as a normal Journal Entry), it does not handle TDS on interest, it has no reports or maturity reminders of its own, and it does not connect to your bank. ERPNext's standard notifications on the Maturity Date field can be used for reminders.

## Licence

GNU General Public License v3. See [license.txt](license.txt).

## Documentation and support

Built and maintained by [FinByz Tech](https://finbyz.tech/erpnext), an ERPNext partner founded in 2016.

- Guide with screenshots: [FD Management for ERPNext](https://finbyz.tech/erpnext/apps/fd-management-erpnext)
- More open-source apps: [ERPNext apps by FinByz](https://finbyz.tech/erpnext/apps)
- Help with set-up or changes: [contact us](https://finbyz.tech/contact)
