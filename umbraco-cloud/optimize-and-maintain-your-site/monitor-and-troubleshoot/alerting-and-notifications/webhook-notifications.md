---
description: >-
  Receive Umbraco Cloud alert notifications on your own endpoint. Learn about
  the webhook URL requirements, payload, secret header, and retries.
tags:
  - ai-generated
---

# Webhook Notifications

A webhook destination sends alert notifications from [Alerting and Notifications](README.md) to an endpoint you control. Use webhooks to connect alerts to tools such as Slack, Microsoft Teams, PagerDuty, or your own systems.

Each notification is sent as an HTTP `POST` request with a JSON body.

## URL Requirements

A webhook URL must meet the following requirements:

* The URL uses `https://`.
* The URL uses a hostname. Raw IP addresses are not allowed.
* The URL is up to 500 characters long.
* The URL does not contain a username or password.

The host must resolve to a public IP address. Requests to private or internal addresses are blocked.

Redirects are not followed. Enter the final URL of your endpoint.

## Payload

The following example shows the payload for a failed deployment:

{% code title="Webhook payload" %}
```json
{
  "alertId": "3f2b8c1e-6a4d-4e0b-9a51-2c7d8e9f0a12",
  "scope": "Project",
  "projectAlias": "my-project",
  "projectUrl": "https://www.s1.umbraco.io/project/my-project",
  "environmentName": "Live",
  "timeFired": "2026-09-25T08:14:03Z",
  "alertName": "Deployment",
  "details": "Deployment failed for my-project: Development → Live",
  "customerMetadata": {
    "severity": "high"
  },
  "isTest": false
}
```
{% endcode %}

| Field | Description |
| --- | --- |
| `alertId` | ID of the alert. The ID is the same on every retry of the notification, so you can use it to ignore duplicates. Include the ID when contacting support. |
| `scope` | Whether a project rule or an organization rule sent the notification: `Project` or `Organization`. |
| `projectAlias` | The project's alias. |
| `projectUrl` | The full URL of the project in the Umbraco Cloud Portal. |
| `environmentName` | The environment the event happened on. Empty for hostname monitor alerts. |
| `timeFired` | When the alert fired, in UTC (ISO 8601 format). |
| `alertName` | The event type: `DDoS`, `Autoheal`, `Deployment`, `Autoupgrade`, or `CustomHostnameMonitorFailed`. The outcome, such as failed or completed, is in `details`. |
| `details` | A human-readable description of what happened. Can be empty. |
| `customerMetadata` | The rule's priority as `severity`: `critical`, `high`, `medium`, or `low`. |
| `isTest` | `true` when the notification was sent with [Send test](README.md#test-an-alert-rule). |

### Hostname Monitor Alerts

[Hostname monitor](README.md#hostname-monitor) alerts have no environment. Their payload has three extra fields, and `environmentName` is empty:

{% code title="Webhook payload for a hostname monitor alert" %}
```json
{
  "alertId": "8d1e4a27-5b3c-4f60-a9e2-71c0d4b8f356",
  "scope": "Project",
  "projectAlias": "my-project",
  "projectUrl": "https://www.s1.umbraco.io/project/my-project",
  "environmentName": "",
  "timeFired": "2026-09-25T08:14:03Z",
  "alertName": "CustomHostnameMonitorFailed",
  "details": "shop.example.com: The hostname failed its check from 2 locations: Frankfurt, DE (HTTP 503) and London, GB (no response).",
  "customerMetadata": {
    "severity": "high"
  },
  "isTest": false,
  "hostname": "shop.example.com",
  "monitorId": "5c9a7e12-3f4b-4d8a-b6e0-2a1f9c8d7e64",
  "monitorUrl": "https://www.s1.umbraco.io/project/my-project/hostname-monitoring"
}
```
{% endcode %}

| Field | Description |
| --- | --- |
| `hostname` | The hostname the monitor checks, without `https://`. Includes the path if the monitor checks one. |
| `monitorId` | ID of the hostname monitor. |
| `monitorUrl` | The URL of the project's Hostname Monitoring page in the Umbraco Cloud Portal. |

These fields are only included in hostname monitor alerts.

The payload is not versioned, and new fields can be added.

{% hint style="info" %}
Check `isTest` before triggering any action, such as paging an on-call engineer. Test notifications use your real project and environment, so the other fields look like a real alert.
{% endhint %}

## Secure Your Webhook With a Secret

You can add an optional secret of up to 512 characters to a webhook destination. The Cloud Portal labels the field **Signing secret**.

Umbraco Cloud sends your secret in the `uc-webhook-auth` header of every request. The secret is sent as plain text and is not used to sign the request.

If the header is missing, or the value doesn't match your secret, reject the request.

The secret is stored encrypted and is not shown again after you save it. The Cloud Portal shows **Secret set** instead. To change the secret, add the webhook as a new destination with the new secret. Then remove the old destination.

## Delivery and Retries

* Your endpoint must respond with a `2xx` status code. Any other response counts as a failed delivery, including redirects.
* Each attempt times out after 10 seconds. Respond quickly, and do any slow processing afterwards.
* Timeouts, connection errors, `408`, and `5xx` responses are retried. Umbraco Cloud makes up to 3 attempts in total.
* Other `4xx` responses are not retried. A `4xx` response usually means the request was rejected on purpose, for example because of a wrong secret.

The alert history shows each webhook destination as **Delivered** or **Failed**. For more information, see the [Delivery Results per Destination](README.md#delivery-results-per-destination) section.

## Troubleshooting Failed Deliveries

If the alert history shows **Failed** for a webhook destination, check the following:

* The URL is public and uses HTTPS.
* The endpoint responds within 10 seconds.
* The endpoint returns a `2xx` status code.
* The endpoint accepts the secret you set, if any.

Use [Send test](README.md#test-an-alert-rule) to check the destination again after making changes.
