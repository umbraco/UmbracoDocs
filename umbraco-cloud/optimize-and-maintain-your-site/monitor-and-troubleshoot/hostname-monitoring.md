---
description: >-
  Hostname monitoring lets you track the availability and response times of
  your websites, and get notified when a monitor fails.
---

# Hostname Monitoring

Hostname monitoring in Umbraco Cloud allows users to track the availability and response times of their websites. This feature helps ensure optimal website performance. Users can add, edit, and view hostname monitors through the Umbraco Cloud Portal. A historical overview of uptime is available in the **Ping Results** section.

{% hint style="info" %}
A monitor on its own doesn't send notifications. The recommended approach is to create a Hostname monitor alert rule for each monitor, so you know when your site stops responding. See the [Get Notified When a Monitor Fails](#get-notified-when-a-monitor-fails) section.
{% endhint %}

Hostname monitoring can be accessed under **Insights > Hostname Monitoring** on your project in the Umbraco Cloud Portal.

## Hostname Monitor Configuration

* **Hostname**: The domain or subdomain to monitor (e.g., `https://example.com` or `http://web.example.com`). Users can also monitor hostnames outside of Umbraco Cloud, such as static frontend websites hosted elsewhere for Heartcore projects.
* **Frequency**: The interval at which the hostname is checked (for example, every X minutes). Valid values: 5, 10, 15, and 30 minutes. Frequencies of 60 minutes and longer are no longer available, because alerts aren't reliable at those intervals. A shorter interval also means you're notified sooner when the monitor fails.
* **Locations**: Users can select multiple locations to ping the web application from. Supported regions include Europe, the US, Australia, and the UK. A Hostname monitor alert is only sent when more than half of the locations fail. With more locations, a problem at a single location doesn't send an alert.
* **Max Response Time**: The maximum acceptable response time in seconds. Must be greater than 0.
* **Expected Status Code**: The HTTP status code that indicates a successful response (for example, `200`, `301`, or `404`). Any status code can be monitored, and this value determines whether the UI marks the response as a failure or success. Alert rules don't use this value. For alerts, only a `2xx` response counts as a success.
* **Monitor Enabled**: Toggle to enable or disable monitoring. Disabling a monitor stops the pings but retains history in **Ping Results**. A disabled monitor doesn't send alerts.

## Get Notified When a Monitor Fails

The recommended approach is to create an alert rule for every monitor. Without one, a failing monitor is only visible in the Cloud Portal.

To create an alert rule for a monitor:

1. Go to **Insights** → **Alerting & Notifications** on your project.
2. Select **New rule**.
3. Select the **Hostname monitor failed** event type, and select the monitor.
4. Add an email address or webhook URL to notify.
5. Select **Create alert rule**.

The rule sends a notification when more than half of the monitor's locations fail. Each rule watches one monitor. For all rule settings, see the [Alerting and Notifications](alerting-and-notifications/README.md#hostname-monitor) article.

The monitor list shows which monitors have alert rules:

* A bell icon means one or more alert rules use the monitor.
* A crossed-out bell icon means no alert rules use the monitor, and you aren't notified when it fails.

Above the list, a notice shows how many of your monitors have no alert rules.

### Delete a Monitor That Alert Rules Use

When you delete a monitor that alert rules use, the Cloud Portal warns you first. The rules stay, but they can no longer send alerts. To pause a monitor, switch it off instead of deleting it.

For more information, see the [When a Monitor Is Deleted](alerting-and-notifications/README.md#when-a-monitor-is-deleted) section.

## ASP.NET Core Health Checks Example

You can use [ASP.NET Core Health Checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-9.0) to monitor the health of your application and its dependencies.

The simplest health check implementation looks like this:

```csharp
// Add health checks
builder.Services.AddHealthChecks();

// Map health check endpoint
app.MapHealthChecks("/health");
```

After creating a health check endpoint (e.g. `/health`) and implementing the `IHealthCheck` interface, your application can expose its internal state by returning a standard HTTP status:

* `200 OK` if healthy  
* `503 Service Unavailable` or similar if unhealthy

Umbraco Cloud hostname monitoring checks any path, like `https://customhostname.com/health`, using HTTP response codes to determine if the application is reachable and healthy.

## Ping Results

* Displays logs of pings, including:
  * Timestamp
  * Duration
  * Monitoring server location
  * Response code
* A response code different from `200` may indicate an issue.

{% hint style="info" %}
The Ping Results table also shows [platform and CMS events](traffic-and-performance.md#platform-and-cms-events), making it possible to see how different events impact performance.
{% endhint %}

## Plan Limitations

| Plan     | Lowest Frequency | Max Locations | Historical Data | Hostnames Monitors Supported |
| -------- | ---------------- | ------------- | --------------- | ---------------------------- |
| Starter  | 10 minutes       | 2             | 1 month         | 1                            |
| Standard | 10 minutes       | 3             | 3 months        | 5                            |
| Pro      | 5 minutes        | All           | 12 months       | 20                           |

## Notes

* A Ping Result response code of `-7` indicates a timeout. The hostname was unreachable within the timeout period of 60 seconds.
* Ensure that monitored hostnames resolve correctly and are accessible to avoid false alerts.

## Negative Status Codes

Hostname monitoring shows a number of custom HTTP response codes beyond the standard. These response codes are based on [Chromium's response codes](https://source.chromium.org/chromium/chromium/src/+/main:net/base/net_error_list.h) and give you more details about error responses.

| Code  | Error Code                                                | Description                                                                                                                                                                                                                  |
| ----- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -2    | net::ERR_FAILED                                          | Generic network error                                                                                                                                                                                                        |
| -3    | net::ERR_ABORTED                                         | An operation was aborted (due to user action).                                                                                                                                                                               |
| -7    | net::ERR_TIMED_OUT                                      | Timed out                                                                                                                                                                                                                    |
| -10   | net::ERR_ACCESS_DENIED                                  | Access denied                                                                                                                                                                                                                |
| -20   | net::ERR_BLOCKED_BY_CLIENT                             | Blocked                                                                                                                                                                                                                      |
| -100  | net::ERR_CONNECTION_CLOSED                              | Connection was closed: TCP Finish (FIN)                                                                                                                                                                                              |
| -101  | net::ERR_CONNECTION_RESET                               | Connection was reset: TCP Reset (RST)                                                                                                                                                                                               |
| -102  | net::ERR_CONNECTION_REFUSED                             | Connection was refused                                                                                                                                                                                                       |
| -103  | net::ERR_CONNECTION_ABORTED                             | Connection was aborted (No Acknowledgement received)                                                                                                                                                                                     |
| -104  | net::ERR_CONNECTION_FAILED                              | Connection attempt failed                                                                                                                                                                                                    |
| -105  | net::ERR_NAME_NOT_RESOLVED                             | Host name could not be resolved                                                                                                                                                                                              |
| -106  | net::ERR_INTERNET_DISCONNECTED                          | Internet connection lost                                                                                                                                                                                                     |
| -107  | net::ERR_SSL_PROTOCOL_ERROR                            | SSL protocol error                                                                                                                                                                                                           |
| -108  | net::ERR_ADDRESS_INVALID                                | Invalid IP address and/or port number                                                                                                                                                                                        |
| -109  | net::ERR_ADDRESS_UNREACHABLE                            | Unreachable IP address                                                                                                                                                                                                       |
| -110  | net::ERR_SSL_CLIENT_AUTH_CERT_NEEDED                 | Server requested a client certificate for SSL client authentication                                                                                                                                                          |
| -112  | net::ERR_NO_SSL_VERSIONS_ENABLED                      | No SSL protocol versions are enabled                                                                                                                                                                                         |
| -113  | net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH              | Client and server don't support a common SSL protocol version or cipher suite                                                                                                                                                |
| -114  | net::ERR_SSL_RENEGOTIATION_REQUESTED                   | Server requested a renegotiation (re-handshake)                                                                                                                                                                              |
| -116  | net::ERR_CERT_ERROR_IN_SSL_RENEGOTIATION             | During SSL renegotiation (re-handshake), the server sent a certificate with an error                                                                                                                                         |
| -117  | net::ERR_BAD_SSL_CLIENT_AUTH_CERT                    | SSL handshake failed because of a bad or missing client certificate                                                                                                                                                          |
| -118  | net::ERR_CONNECTION_TIMED_OUT                          | Timed out                                                                                                                                                                                                                    |
| -123  | net::ERR_SSL_NO_RENEGOTIATION                          | Peer sent an SSL no_renegotiation alert message                                                                                                                                                                             |
| -138  | net::ERR_ACCESS_DENIED                                  | Access denied                                                                                                                                                                                                                |
| -141  | net::ERR_SSL_CLIENT_AUTH_SIGNATURE_FAILED            | Unable to sign the CertificateVerify data of an SSL client auth handshake with the client certificate's private key                                                                                                          |
| -145  | net::ERR_WS_PROTOCOL_ERROR                             | WebSocket protocol error - connection terminated due to a malformed frame or other protocol violation                                                                                                                        |
| -147  | net::ERR_ADDRESS_IN_USE                                | Failed to bind to an address because already in use                                                                                                                                                                          |
| -148  | net::ERR_SSL_HANDSHAKE_NOT_COMPLETED                  | SSL handshake has not completed                                                                                                                                                                                              |
| -149  | net::ERR_SSL_BAD_PEER_PUBLIC_KEY                     | SSL peer's public key is invalid                                                                                                                                                                                             |
| -150  | net::ERR_SSL_PINNED_KEY_NOT_IN_CERT_CHAIN          | Certificate didn't match built-in public key pins for the host name                                                                                                                                                          |
| -151  | net::ERR_CLIENT_AUTH_CERT_TYPE_UNSUPPORTED           | Server request for client certificate did not contain any types we support                                                                                                                                                   |
| -152  | net::ERR_ORIGIN_BOUND_CERT_GENERATION_TYPE_MISMATCH | Server requested one type of cert, then requested a different type while the first was still being generated                                                                                                                 |
| -153  | net::ERR_SSL_DECRYPT_ERROR_ALERT                      | SSL peer sent us a fatal decrypt_error alert                                                                                                                                                                                |
| -156  | net::ERR_SSL_SERVER_CERT_CHANGED                      | SSL server certificate changed in a renegotiation                                                                                                                                                                            |
| -157  | net::ERR_SSL_INAPPROPRIATE_FALLBACK                    | SSL server indicated that an unnecessary TLS version fallback was performed                                                                                                                                                  |
| -158  | net::ERR_CT_NO_SCTS_VERIFIED_OK                      | All Signed Certificate Timestamps failed to verify                                                                                                                                                                           |
| -159  | net::ERR_SSL_UNRECOGNIZED_NAME_ALERT                  | SSL server sent us a fatal unrecognized_name alert                                                                                                                                                                          |
| -164  | net::ERR_SSL_CLIENT_AUTH_CERT_BAD_FORMAT            | Failed to import a client certificate from the platform store into the SSL library                                                                                                                                           |
| -165  | net::ERR_SSL_FALLBACK_BEYOND_MINIMUM_VERSION         | SSL server requires falling back to a version older than the configured minimum fallback version                                                                                                                             |
| -166  | net::ERR_ICANN_NAME_COLLISION                          | Resolving a hostname to an IP address list included the IPv4 address "127.0.53.53". This is a special IP address which Internet Corporation for Assigned Names and Numbers (ICANN) has recommended to indicate there was a name collision, and alert admins to a potential problem |
| -200  | net::ERR_CERT_COMMON_NAME_INVALID                     | Server responded with a certificate whose common name did not match the hostname                                                                                                                                             |
| -201  | net::ERR_CERT_DATE_INVALID                             | Server responded with a certificate that is either expired or not valid yet                                                                                                                                                  |
| -202  | net::ERR_CERT_AUTHORITY_INVALID                        | Server responded with a certificate signed by an untrusted authority                                                                                                                                                         |
| -203  | net::ERR_CERT_CONTAINS_ERRORS                          | Server responded with a certificate that contains errors                                                                                                                                                                     |
| -204  | net::ERR_CERT_NO_REVOCATION_MECHANISM                 | Certificate has no mechanism for determining if it is revoked                                                                                                                                                                |
| -205  | net::ERR_CERT_UNABLE_TO_CHECK_REVOCATION             | Revocation information for the security certificate for this site is not available                                                                                                                                           |
| -206  | net::ERR_CERT_REVOKED                                   | Server responded with a certificate that has been revoked                                                                                                                                                                    |
| -207  | net::ERR_CERT_INVALID                                   | Server responded with a certificate that is invalid                                                                                                                                                                          |
| -208  | net::ERR_CERT_WEAK_SIGNATURE_ALGORITHM                | Server responded with a certificate that is signed using a weak signature algorithm                                                                                                                                          |
| -210  | net::ERR_CERT_NON_UNIQUE_NAME                         | Host name specified in the certificate is not unique                                                                                                                                                                         |
| -211  | net::ERR_CERT_WEAK_KEY                                 | Server responded with a certificate that contains a weak key                                                                                                                                                                 |
| -212  | net::ERR_CERT_NAME_CONSTRAINT_VIOLATION               | Certificate claimed DNS names that are in violation of name constraints                                                                                                                                                      |
| -213  | net::ERR_CERT_VALIDITY_TOO_LONG                       | Certificate's validity period is too long                                                                                                                                                                                    |
| -324  | net::ERR_EMPTY_RESPONSE                                 | Server closed the connection without sending any data                                                                                                                                                                        |
| -803  | net::ERR_DNS_TIMED_OUT                                 | DNS lookup timed out                                                                                                                                                                                                         |
| -9999 | unknown error                                             | Error not mapped                                                                                                                                                                                                             |
