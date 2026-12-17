# Payments

In this article, you can find information on the following:

* How to add, change, and remove credit cards.
* What happens when a payment fails.
* How to view and download invoices.
* How your invoice is calculated.

## Open your organization

To manage payments, select the **Organization** icon in the top-right corner of the Umbraco Cloud Portal.

![The Organization icon in the top bar of the Umbraco Cloud Portal](../../.gitbook/assets/organization-button.png)

The payment pages are under **Finance** in the organization menu.

![The Finance section in the organization menu](../../.gitbook/assets/org-menu-finance.png)

## Payment methods

To view your credit cards, go to **Finance** and select **Payment Methods**.

The primary card pays for all subscriptions in the organization. Umbraco Cloud charges the primary card on the 1st of each month.

You set up payment for a project after you create the project. On the **Setup payment** page, you select the organization that pays for the project. This can be a different organization than the one that owns the project. The project uses the primary card of the paying organization.

![The Payment methods page with the primary card and a second card](../../.gitbook/assets/payment-methods.png)

### Add a credit card

1. Select **+ Add Payment Method**.
2. Enter the card details on the payment page.

When you return to the **Payment Methods** page, a message tells you if the card was added.

### Change the primary card

To use a different card for payments, select **Set as Primary** on that card.

### Remove a credit card

To remove a card, select the trash can icon on the card.

You cannot remove the primary card. Set another card as primary first.

Cards that have expired show the **Expired** tag.

### If you cannot add a card

If the portal cannot add the card, it shows an error message. Ask your bank to allow recurring payments on the card. You can also try a different card.

## When a payment fails

If the monthly payment fails, Umbraco Cloud sends an email to the **Company Email** of your organization. You find this address on the [Information](organizations/README.md#information) page of the organization. Umbraco Cloud also sends the invoices to this address. All projects on the invoice change to the **Unpaid** status.

Umbraco Cloud tries the payment again one time each day. While a project is unpaid, the following happens:

| Days after the failed payment | What happens |
| --- | --- |
| 0 to 13 | Your website and the Umbraco backoffice keep working. In the Umbraco Cloud Portal, you can only set up payment or delete the project. |
| 14 | Umbraco Cloud disables the project. All environments stop, including the Live environment. |
| 28 | Umbraco Cloud deletes the project. |

While a project is unpaid, Umbraco Cloud sends reminder emails to the **Company Email** and to the [technical contacts](../project-features/team-members/technical-contact.md) of the project. Umbraco Cloud also sends an email when it disables or deletes the project.

### Fix a failed payment

The email and the project page in the Umbraco Cloud Portal show why the payment failed.

| Reason | What to do |
| --- | --- |
| The primary card has expired | Add a new card, or set another card as primary. |
| The organization has no primary card | Add a card. |
| The card issuer refused the payment | Contact your bank, or set another card as primary. |
| Other reasons, for example not enough funds or a card limit | Contact your bank, or set another card as primary. If the problem continues, contact Umbraco Support. |

The next daily attempt uses the new primary card within 24 hours.

When the payment succeeds, the project changes back to **Paid**. If Umbraco Cloud disabled the project, all environments start again.

## Payment and invoices

{% hint style="warning" %}
The invoices in this list are for **projects paid by credit card**.

Projects billed annually by invoice are excluded, as these invoices are handled manually and sent via email.
{% endhint %}

Umbraco Cloud sends one invoice by email each month. The invoice includes all projects that you pay for by credit card.

To view your invoices, go to **Finance** and select **Payment History**. The list shows the following for each invoice:

* The due date
* The total amount
* The payment status
* A download button, for paid invoices only

![Payment History with a list of paid invoices](../../.gitbook/assets/payment-history.png)

{% hint style="info" %}
Some older invoices can be missing from the list because of an upgrade of the payment system. To get a missing invoice, contact Umbraco Support.
{% endhint %}

The downloaded invoice lists the projects that you pay for by credit card. For what each line covers, see [How your invoice is calculated](#how-your-invoice-is-calculated).

![Invoice for projects](../../.gitbook/assets/invoice.png)

## How your invoice is calculated

This section applies to projects paid by credit card. Hourly billing does not apply to projects billed by invoice.

Umbraco Cloud creates the invoice on the 1st of each month. The invoice has two types of lines:

* Plans and legacy Dedicated Resource options are billed per month, in advance, for the month that starts on the invoice date.
* Dedicated Resources and Redis Cache are billed per hour, after use.

### How Dedicated Resources are billed

From 1 January 2027, Dedicated Resources are billed per hour of use. You pay the hourly price for each hour that Dedicated Resources are enabled on the project.

The Cloud Portal shows the monthly price and the hourly price of each dedicated option. You can also find the prices on the [Umbraco Cloud scaling](https://umbraco.com/products/umbraco-cloud/umbraco-cloud-scaling) page.

The invoice shows the total for the hours you used, so the amount depends on the number of hours in the month. For example, if an option costs €0.50 per hour:

* A month of 31 days (744 hours) costs €372.
* A month of 30 days (720 hours) costs €360.

The price in this example is not a real price.

If you scale to another dedicated option, you pay the hours on each option at the hourly price of that option.

### Legacy Dedicated Resource options

Some projects use a legacy Dedicated Resource option, for example Dedicated Standard 1 or Dedicated Pro 2. Legacy options are billed per month in advance, also after 1 January 2027.

When you move a project from a legacy option to a current option, hourly billing starts on the day of the move. The current options are Extra Small, Small, Medium, and Large. The month that you already paid for the legacy option is not refunded. To change the option, see [Dedicated Resources](../../build-and-customize-your-solution/set-up-your-project/project-settings/dedicated-resources.md).

### Usage period for hourly lines

A usage period starts on the 26th of one month and ends on the 25th of the next month. The invoice bills the usage period that ended on the 25th of the previous month. For example, the invoice of 1 March 2027 bills the hours from 26 January to 25 February 2027.

The usage period ends on the 25th so that all usage data is ready when Umbraco Cloud creates the invoice.

### The first invoices with hourly billing

* The invoice of 1 January 2027 shows Dedicated Resources with a price of €0 because the hours are billed after use.
* The invoice of 1 February 2027 bills the hours from 1 to 25 January 2027.
* The invoice of 1 March 2027 bills the hours from 26 January to 25 February 2027.

### What an hourly line shows

Each hourly line for Dedicated Resources or Redis Cache shows:

* The number of hours.
* The price per hour.
* The first and last day of use.

If Dedicated Resources or Redis Cache were not enabled for the entire usage period, the invoice has one line for each continuous set of days.

### When you delete a project

When you delete a project, Umbraco Cloud bills the hours of Dedicated Resources and Redis Cache up to the day of deletion. The hours are on the invoice for the usage period that includes the day of deletion.
