---
description: >-
  Configure the reporting time zone Umbraco Commerce AI uses, and learn which
  reporting periods the tools support.
---

# Configuration

Umbraco Commerce AI works without configuration. This article covers the one setting it adds and the reporting periods the tools support.

## Reporting time zone

The reporting time zone decides when a day starts and ends. It defines "today", the last 7 days, and every other reporting period.

Set it in `appsettings.json` with an Internet Assigned Numbers Authority (IANA) time zone ID, for example `Europe/Copenhagen`. A Windows time zone ID, such as `Romance Standard Time`, also works:

{% code title="appsettings.json" %}
```json
{
  "Umbraco": {
    "Commerce": {
      "AI": {
        "Reporting": {
          "TimeZone": "Europe/Copenhagen"
        }
      }
    }
  }
}
```
{% endcode %}

| Setting                                  | Default             | Description                                                                 |
| ---------------------------------------- | ------------------- | --------------------------------------------------------------------------- |
| `Umbraco:Commerce:AI:Reporting:TimeZone` | Server's local time | An IANA or Windows time zone ID whose calendar days define the reporting periods. |

If the value is empty, the server's local time zone is used. If the value isn't a valid time zone ID, a warning is logged and the server's local time zone is used.

{% hint style="info" %}
Umbraco Commerce has no store time zone. The Analytics dashboard in the **Commerce** section uses the time zone of the viewer's browser. Figures from the Copilot and the dashboard match only when the browser's time zone matches this setting.
{% endhint %}

## Reporting periods

Tools that report on a period take one of these periods. The server works out the dates, so the AI model never calculates dates itself.

| Period       | Covers                                                  |
| ------------ | ------------------------------------------------------- |
| `today`      | Today so far.                                           |
| `7d`         | The last 7 days, including today. Used for "this week". |
| `30d`        | The last 30 days, including today.                      |
| `90d`        | The last 90 days, including today.                      |
| `this-month` | The 1st of the current month up to today.               |
| `last-month` | The whole previous calendar month.                      |

Each period is compared with the period of the same length directly before it. For example, `7d` is compared with the 7 days before it. A tool result includes the resolved dates and whether the period includes today. The agent can then tell you which dates an answer covers and that today's figures are not complete yet.

Other windows, such as "this quarter", "last week", or a date range, aren't supported. The Copilot tells you so and suggests the closest supported periods. See [Asking Commerce Questions](asking-commerce-questions.md#periods).

`commerce_get_customer_base_health` doesn't use these periods. It reports on complete calendar months instead: 2 to 12 months, 6 by default, ending last month. Those months are calendar months in Coordinated Universal Time (UTC), so the reporting time zone doesn't apply to them. Dates shown in tool results, such as order dates and expiry dates, are also in UTC.

When you don't mention a period, each tool uses its own default. For example, `commerce_get_store_pulse` reports on the last 7 days, and `commerce_get_refund_insights` on the last 30 days. `commerce_search_orders` searches all orders unless you name a period.
