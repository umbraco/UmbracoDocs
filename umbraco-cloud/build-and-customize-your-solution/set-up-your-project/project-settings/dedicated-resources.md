# Dedicated Resources

_Dedicated Resources_ is a feature on Umbraco Cloud that gives you the option to move your project to a dedicated server. You can choose between a number of _dedicated options_ depending on the amount of resources you will need for your project.

In this article, you can read about how to move your Umbraco Cloud project to dedicated resources. You can also find information about what you need to be aware of before doing so.

## Before you move your project to dedicated resources

Before you decide to move your Umbraco Cloud project, you need to consider a few things:

* Umbraco Cloud offers dedicated resources on the Starter, Standard, Professional, and Enterprise plans. The dedicated options available depend on your plan. For the current options and prices per plan, see the [Umbraco Cloud scaling](https://umbraco.com/products/umbraco-cloud/umbraco-cloud-scaling/) page.
* Moving from a shared resource to a dedicated resource will change the outgoing IP of the project. If your solution has an external service that requires whitelisting the outgoing IP, we advise you to enable the static outbound IP feature for your project and share that static outbound IP address with the third party. The static outbound IP address will not change when moving from a shared resource to a dedicated resource. For more info on static lease, visit the documentation for [external services](../../../expand-your-projects-capabilities/external-services/).

## How to move from shared to dedicated

The first step in moving to a dedicated resource is to access your project in the project overview at [Umbraco.io](https://www.s1.umbraco.io/projects).

* Find and select the project that you want to move to dedicated resources.
* Select _Dedicated Resources_ from the Management menu:

<figure><img src="../../../.gitbook/assets/image (10).png" alt="Dedicated resources"><figcaption><p>Dedicated resources</p></figcaption></figure>

* Choose from the dedicated options available on your plan. For each dedicated option, you see its name, the memory and CPU cores, and the price. For how the price is billed, see [How dedicated resources are billed](#how-dedicated-resources-are-billed).

<figure><img src="../../../.gitbook/assets/Dedicated_Options_Standard.png" alt="Dedicated plan options for Standard plan"><figcaption><p>Dedicated plan options (Standard plan)</p></figcaption></figure>

* By hitting the "Upgrade" button on your dedicated option of choice and confirming this, you will be redirected to the project page, where you will be notified when the move to a dedicated resource has been completed.

{% hint style="info" %}
Are you moving your Cloud project to a dedicated resource in the middle of the month? What you pay depends on how you pay for the project. For details, see [How dedicated resources are billed](#how-dedicated-resources-are-billed).
{% endhint %}

## Moving to a higher or lower dedicated server

When on dedicated resources, you can scale the dedicated server up or down between the dedicated options available on your plan. For the options available on each plan, see the [Umbraco Cloud scaling](https://umbraco.com/products/umbraco-cloud/umbraco-cloud-scaling/) page.

Once it has been scaled, the environment will do a [Cold Boot](https://docs.umbraco.com/umbraco-cms/reference/notifications/hot-vs-cold-restarts?q=cold+boot#cold-start), which will restart the environment.

## How to move from dedicated to shared

Moving away from dedicated resources and back to a shared plan can be done from the _Dedicated Resources_ page.

![Downgrade](../../../.gitbook/assets/DowngradeA.png)

* By hitting "Downgrade to shared" and confirming your choice, you will be redirected to the project page, where you will be notified when the move back to a shared resource has been completed.
* Your Cloud project is now back on a shared resource.

## How dedicated resources are billed

How Umbraco Cloud bills a dedicated option depends on how you pay for the project.

### Projects paid by credit card

From 1 January 2027, dedicated resources on projects paid by credit card are billed per hour of use. Until 31 December 2026, dedicated resources are billed per month in advance.

With hourly billing, you pay the hourly price for each hour that the dedicated server runs. Umbraco Cloud bills the hours after you use them. For the usage period that each invoice covers, see [How your invoice is calculated](../../../begin-your-cloud-journey/the-cloud-portal/payments.md#how-your-invoice-is-calculated).

The Cloud Portal shows the monthly price and the hourly price of each dedicated option. Your monthly invoice shows the total for the hours you used. As a result, the amount for a month depends on the number of hours in that month:

* A month with 31 days costs a little more than the monthly price.
* A month with 28 days costs a little less than the monthly price.

For example, with the 2027 prices, the Small option costs €0.43 per hour and €315 per month. A full month of 31 days (744 hours) costs €319.92.

If you scale the dedicated server up or down, you pay the hours on each dedicated option at the hourly price of that option.

### Earlier dedicated options

Some projects use an earlier dedicated option, for example Dedicated Standard 1 or Dedicated Pro 2. Earlier dedicated options are billed per month in advance, also after 1 January 2027.

When you move a project from an earlier dedicated option to a current one, hourly billing starts on the day of the move. The current options are Extra Small, Small, Medium, and Large. The month that you already paid for the earlier dedicated option is not refunded.

### Projects billed by invoice

The billing of dedicated resources on projects billed by invoice does not change.

## Frequently asked questions

Wondering what happens when you move your environment to a dedicated server? Below you can find a list of the most frequently asked questions, including answers.

### Will it move all the environments to the dedicated server?

You can choose to only move your live environment to the dedicated server.

### How will the resources be split between the environments?

All environments on the project moved to dedicated will share the resources of the dedicated server.

### Will the customer be able to work on the project during the move?

It will not be possible to work on the project while it is being moved to the dedicated server. The move takes a couple of minutes, and during that time the backoffice will not respond as usual.

### Will the environments be moved at the same time or one by one?

All environments that have been selected to be moved, will be moved simultaneously.

### Will the live environment be unavailable while the Project is moved?

There will always be an active live environment that continues to serve requests and be online during the move operation. When the moved live environment is ready and responding to requests, the hostnames will be switched to point to the moved environment.

If you have any other questions regarding dedicated resource, feel free to reach out to [Umbraco Support](mailto:contact@umbraco.com).
