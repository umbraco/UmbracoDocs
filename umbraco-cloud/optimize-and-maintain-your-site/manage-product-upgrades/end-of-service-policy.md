# End-of-Service Policy for Umbraco Cloud Projects

To keep Umbraco Cloud secure and reliable, projects running versions of Umbraco CMS that reach End-of-Life (EOL) follow a clear and predictable lifecycle.

This policy explains what happens at each stage and how long projects remain hosted.

## 1. Continued Hosting After EOL

A Long-Term Support (LTS) version of Umbraco CMS is supported for **3 years** from its release date. After that, it reaches its End-of-Life date and no longer receives standard updates.

When an LTS version reaches its End-of-Life date:

* **Hosting continues on Umbraco Cloud for 3 more years.**
* For the first 2 years, projects continue on their current hosting.
* For the final 12 months, projects must run on dedicated resources (see section 2).

In total, an LTS version can be hosted on Umbraco Cloud for **6 years** from its release date.

Projects on Standard-Term Support (STS) versions follow the same principle: they remain hosted through the lifecycle of the LTS they are based on.

Extended Long-Term Support (XLTS) is available for End-of-Life versions of Umbraco CMS and provides security and compliance patches after End-of-Life. XLTS does not change the hosting timeline in this policy. For information and availability, see [Extended Long-Term Support on umbraco.com](https://umbraco.com/products/knowledge-center/long-term-support-and-end-of-life/xlts/).

## 2. Final Year on Dedicated Resources

Two years after the End-of-Life date, projects on that version are **required to run on dedicated resources**. This is the Dedicated Resources date, shown for each version in the End-of-Service Overview below. The requirement keeps unsupported software from affecting the shared hosting environment.

Projects can run on Dedicated Resources for the final **12 months**, until End-of-Service.

* **Start the move yourself before the Dedicated Resources date.** Moving restarts the site, so start it at a time that suits you from **Management** > **Dedicated Resources** in the Umbraco Cloud Portal. From the Dedicated Resources date, you can also start the move from the project page.
* **If the move has not been initiated** after the Dedicated Resources date, Umbraco can move the project, and the site restarts when it is moved.
* **Dedicated Resources charges apply** from when the project is moved to Dedicated Resources.
* Charges are based on the **lowest Dedicated Resources tier available** for the project's Umbraco Cloud plan. You can choose a higher tier if the project needs more capacity.
* **Moving does not extend the End-of-Service date.** This includes projects that were already on Dedicated Resources before the Dedicated Resources date.

Before moving, check your project configuration. Pay particular attention to external services that use IP allowlisting, as the outgoing IP address can change.

## 3. End-of-Service

After 12 months on Dedicated Resources:

* Hosting for that Umbraco version **is discontinued**.
* Projects that have not been upgraded or migrated to a supported version are **taken offline**.
* You have **30 days after End-of-Service** to retrieve data and files. After that, they are scheduled for permanent deletion.

To avoid downtime and Dedicated Resources charges, upgrade or migrate to a supported version before the Dedicated Resources date.

## Example Timeline

| Stage               | What Happens                                       | Duration                 |
|---------------------|----------------------------------------------------|--------------------------|
| LTS                 | Full support and updates                           | 3 years from release     |
| After EOL           | Hosting continues, no standard updates             | 2 years                  |
| Dedicated resources | Projects must run on dedicated resources (charged) | 12 months                |
| End-of-Service      | Hosting discontinued, 30 days to retrieve data     | -                        |

**Example dates (Umbraco 13):**

* Released: December 14, 2023
* EOL: December 14, 2026
* Dedicated Resources charges start: December 14, 2028
* Hosting ends: December 14, 2029

Subsequent Standard-term Support (STS) versions are subject to the same End-of-Service date as the preceding LTS version. This means that Umbraco 14, 15, and 16 will be End-of-Service on December 14, 2029.

## Why This Policy Exists

This policy ensures that Umbraco Cloud remains a **secure, stable, and high-performing platform** for all users. Running unsupported software increases security risks and maintenance complexity. 

By defining a clear process and timeline, every customer and partner can plan upgrades with confidence.

## Summary

* An LTS version is supported for 3 years from release and can be hosted on Umbraco Cloud for 6 years in total.
* Hosting continues for 3 years after EOL. Standard updates are no longer provided, but XLTS is available.
* The final 12 months must be on dedicated resources, and Dedicated Resources charges apply. You start the move yourself.
* Hosting ends after those 12 months unless the project is upgraded. Moving to dedicated resources does not extend this date.
* Clear notifications are sent before every stage of the lifecycle.

## End-of-Service Overview

### Active releases

| Version        | Release date          | Release Type | End-of-Life           | Dedicated Resources from | End-of-Service (Umbraco Cloud) |
|----------------|-----------------------|--------------|-----------------------|--------------------------|--------------------------------|
| Umbraco 19     | December 10, 2026     | STS          | December 10, 2027     | November 27, 2030        | November 27, 2031              |
| Umbraco 18     | June 25, 2026         | STS          | June 25, 2027         | November 27, 2030        | November 27, 2031              |
| **Umbraco 17** | **November 27, 2025** | **LTS**      | **November 27, 2028** | **November 27, 2030**    | **November 27, 2031**          |


### Upcoming releases

| Version        | Release date         | Release Type | End-of-Life          | Dedicated Resources from | End-of-Service (Umbraco Cloud) |
|----------------|----------------------|--------------|----------------------|--------------------------|--------------------------------|
| **Umbraco 21** | **December 9, 2027** | **LTS**      | **December 9, 2030** | **December 9, 2032**     | **December 9, 2033**           |
| Umbraco 20     | June 24, 2027        | STS          | June 24, 2028        | November 27, 2030        | November 27, 2031              |


### End-of-life

| Version        | Release date          | Release Type | End-of-Life            | Dedicated Resources from | End-of-Service (Umbraco Cloud) |
|----------------|-----------------------|--------------|------------------------|--------------------------|--------------------------------|
| Umbraco 16     | June 12, 2025         | STS          | June 12, 2026          | December 14, 2028        | December 14, 2029              |
| Umbraco 15     | November 14, 2024     | STS          | November 14, 2025      | December 14, 2028        | December 14, 2029              |
| Umbraco 14     | May 30, 2024          | STS          | May 30, 2025           | December 14, 2028        | December 14, 2029              |
| **Umbraco 13** | **December 14, 2023** | **LTS**      | **December 14, 2026**  | **December 14, 2028**    | **December 14, 2029**          |
| Umbraco 12     | June 29, 2023         | STS          | June 29, 2024          | June 16, 2027            | June 16, 2028                  |
| Umbraco 11     | December 1, 2022      | STS          | December 1, 2023       | June 16, 2027            | June 16, 2028                  |
| **Umbraco 10** | **June 16, 2022**     | **LTS**      | **June 16, 2025**      | **June 16, 2027**        | **June 16, 2028**              |
| Umbraco 9      | September 28, 2021    | STS          | December 16, 2022      | February 24, 2027        | February 24, 2028              |
| **Umbraco 8**  | **February 26, 2019** | **N/A**      | **February 24, 2025**  | **February 24, 2027**    | **February 24, 2028**          |
| **Umbraco 7**  | **November 21, 2013** | **N/A**      | **September 30, 2023** | **January 1, 2027**      | **January 1, 2028**            |

Umbraco 7 and 8 predate the LTS/STS lifecycle and follow the dates shown in the table.

