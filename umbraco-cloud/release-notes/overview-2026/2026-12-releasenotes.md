# December 2026

## Key Takeaways

* **CI/CD Flow changes in Project History** - See who turned CI/CD Flow on or off, and who rotated a CI/CD API key.
* **Web Application Firewall** - Decide which requests reach each of your sites. Allow, challenge, or block requests for each domain from the Cloud Portal.
* **Hostname monitor alerts** - Get an email or webhook notification when one of your hostname monitors reports your site as down.
* **More Hostname Monitoring locations on Starter and Standard** - Starter now checks up to 2 locations every 10 minutes. Standard checks up to 3 locations.
* **Sign in to Kudu with Umbraco ID** - Opening Kudu in a browser now signs you in with Umbraco ID instead of a separate username and password. Git, CLI tools, and CI/CD pipelines are not affected.

## CI/CD Flow changes in Project History

The Project History page now shows changes to the CI/CD Flow setup of your project. Find the page under **Insights** -> **Project History** on your project in the Cloud Portal.

A new entry is added when a user does one of the following:

* Turns CI/CD Flow on for the project.
* Turns CI/CD Flow off for the project.
* Rotates the primary CI/CD API key, the secondary key, or both keys.

Each entry shows who made the change and when. Use the entries to find out who changed the CI/CD Flow setup, for example when an API key has been leaked. An entry for a rotated key shows which key was rotated. The key value is never shown.

For more details, see the [Project History](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/project-history.md) documentation.

## Web Application Firewall

The new Web Application Firewall page lets you decide which requests reach each of your sites. Find the page under **Security** -> **Web Application Firewall** on your project in the Cloud Portal.

Every request passes through four steps, in this order:

* **Allow** - Lets the requests you choose skip the steps below. You can allow by IP address, path, country, or verified bot category.
* **Managed Block** - Stops requests that look like known attacks, such as SQL injection and cross-site scripting (XSS).
* **Challenge** - Answers with a "prove you are human" page. A person passes the page, a bot does not.
* **Block** - Answers with a 403 error.

You choose who is challenged or blocked by continent, country, path, verified bot category, and bot score. Block can also match IP addresses and user agents.

* **Settings for each domain.** A new domain starts with the default settings of its environment. A domain can also have its own settings.
* **Umbraco addresses.** You can block requests on the default `umbraco.io` address and on the deployment address of an environment.
* **Test a visitor.** Preview what your settings do to a request.
* **Pause protection.** Let every request through on one domain while your settings are kept.

The WAF settings under **Transport Security** and the IP filter under **Management API Security** moved to the new page. You can no longer change them on the earlier pages. On 4 January 2027, they are removed from those pages.

For more details, see the [Web Application Firewall](../../build-and-customize-your-solution/set-up-your-project/security/web-application-firewall.md) documentation.

## Hostname monitor alerts

[Alerting and Notifications](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/alerting-and-notifications/README.md) has a new alert type: **Hostname monitor failed**. Create a rule for one of your project's hostname monitors. You get an email or webhook notification when the monitor reports your site as down.

A monitor is reported as down when more than half of its locations fail their checks. With more than one location, a problem at a single location doesn't send an alert. You get one notification per outage, and the notification lists which locations failed and why.

The Hostname Monitoring page now shows which of your monitors have alert rules. A crossed-out bell icon marks a monitor without one, so you can see which monitors don't send alerts. When you delete a monitor that alert rules use, the Cloud Portal warns you first.

Hostname monitor rules are created on a project. Find them under **Insights** -> **Alerting & Notifications** on your project in the Cloud Portal.

For more details, see the [Hostname monitor](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/alerting-and-notifications/README.md#hostname-monitor) section and the [Hostname Monitoring](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/hostname-monitoring.md#get-notified-when-a-monitor-fails) documentation.

## More Hostname Monitoring locations on Starter and Standard

Hostname monitors on Starter and Standard projects can now check from more locations:

| Plan | Lowest frequency | Max locations |
| --- | --- | --- |
| Starter | 10 minutes (was 15) | 2 (was 1) |
| Standard | 10 minutes | 3 (was 2) |

The new limits apply to existing projects. More locations make alerts more reliable.

The 60, 360, 720, and 1440 minute frequencies have been removed, because alerts aren't reliable at those intervals. Monitors now check every 5, 10, 15, or 30 minutes. Frequencies of 60 minutes and longer were migrated to 30 minutes.

For more details, see the [Hostname Monitoring](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/hostname-monitoring.md#plan-limitations) documentation.

## Sign in to Kudu with Umbraco ID

Opening Kudu (Power Tools) in a browser now signs you in with Umbraco ID. Umbraco ID is the same login you use for the Umbraco Cloud Portal.

Previously, the browser showed a username and password prompt when you opened Kudu. Some company browser policies block this type of prompt, which made Kudu unreachable for affected users.

The change works as follows:

* **No separate Kudu login** - If you are already signed in to the Umbraco Cloud Portal, Kudu signs you in automatically. Otherwise, Kudu redirects you to the Umbraco ID sign-in page.
* **Access checked per environment** - Kudu checks your access to the environment on every request.
* **Tools are not affected** - Git, the Azure CLI, Visual Studio, and CI/CD pipelines keep using a username and password as before.

If your browser still shows a username and password prompt, add `/uc-auth/login` to the end of the Kudu URL. This can happen behind some company proxies.

For more information, see the [Power Tools (Kudu)](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/power-tools/README.md#signing-in-to-kudu) article.
