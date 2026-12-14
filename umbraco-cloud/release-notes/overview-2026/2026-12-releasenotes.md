# December 2026

## Key Takeaways

* **Sign in to Kudu with Umbraco ID** - Opening Kudu in a browser now signs you in with Umbraco ID instead of a separate username and password. Git, CLI tools, and CI/CD pipelines are not affected.

## Sign in to Kudu with Umbraco ID

Opening Kudu (Power Tools) in a browser now signs you in with Umbraco ID. Umbraco ID is the same login you use for the Umbraco Cloud Portal.

Previously, the browser showed a username and password prompt when you opened Kudu. Some company browser policies block this type of prompt, which made Kudu unreachable for affected users.

The change works as follows:

* **No separate Kudu login** - If you are already signed in to the Umbraco Cloud Portal, Kudu signs you in automatically. Otherwise, Kudu redirects you to the Umbraco ID sign-in page.
* **Access checked per environment** - Kudu checks your access to the environment on every request.
* **Tools are not affected** - Git, the Azure CLI, Visual Studio, and CI/CD pipelines keep using a username and password as before.

If your browser still shows a username and password prompt, add `/uc-auth/login` to the end of the Kudu URL. This can happen behind some company proxies.

For more information, see the [Power Tools (Kudu)](../../optimize-and-maintain-your-site/monitor-and-troubleshoot/power-tools/README.md#signing-in-to-kudu) article.
