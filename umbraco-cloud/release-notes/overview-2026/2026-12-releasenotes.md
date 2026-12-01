# December 2026

## Key Takeaways

* **Hostname monitor alerts** - Get an email or webhook notification when one of your hostname monitors reports your site as down.
* **More Hostname Monitoring locations on Starter and Standard** - Starter now checks up to 2 locations every 10 minutes. Standard checks up to 3 locations.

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
