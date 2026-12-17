---
description: >-
  Install, update, and run the Umbraco CLI to manage your Umbraco Cloud projects
  from the command line.
tags:
  - early-access
---

# Umbraco CLI

The Umbraco CLI lets you manage your projects from the command line. The Umbraco CLI is open source, and you can find the repository on [GitHub](https://github.com/umbraco/Umbraco.Cli).

## Prerequisites

The Umbraco CLI requires the .NET SDK 10 or later. You can download the .NET SDK from the [.NET download page](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

## Install the Umbraco CLI

```bash
dotnet tool install --global Umbraco.Cli
```

## Update to the latest version of the Umbraco CLI

```bash
dotnet tool update --global Umbraco.Cli
```

## Run the command-line tool

If you installed the command-line tool with the `--global` parameter, the tool is available directly in your shell or terminal from anywhere.

For more information about .NET CLI tools, see the [Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/core/tools/global-tools).

```bash
umbraco
```

The output looks like the following:

```
Description:
  Command-line tool for Umbraco products and services in development and CI pipelines.

Usage:
  umbraco [command] [options]

Options:
  -o, --output <json|text>  The format of the command result written to stdout. [default: text]
  --no-progress             Write progress as plain lines instead of live progress bars and spinners.
  --verbose                 Write HTTP requests and error details to stderr.
  -?, -h, --help            Show help and usage information
  --version                 Show version information

Commands:
  new <template-options>  Create a new Umbraco project in the current directory, optionally for Umbraco Cloud.
  cloud                   Work with Umbraco Cloud projects.
  deploy                  Configure Umbraco Deploy and run schema deployments.
```

## Install the command-line tool in your project

When you work in a team, each machine runs a slightly different local configuration. You can install the Umbraco CLI directly in your project. Other people on the team then get access to the tool without downloading and installing the Umbraco CLI manually.

For more information about installing .NET CLI tools locally, see the [Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/core/tools/global-tools#install-a-local-tool).

1. Make sure the tool manifest is initialized in your project:

```bash
dotnet new tool-manifest
```

2. Install the tool in your project:

```bash
dotnet tool install Umbraco.Cli
```
