---
description: >-
    Core concepts for Prompt Management.
---

# Prompt Concepts

## What is a Prompt?

A prompt is a reusable template that defines instructions for an AI operation. Prompts combine:

- **Instructions** - The actual prompt text with variable placeholders
- **Profile** - Which AI profile (model/settings) to use
- **Contexts** - Brand voice and guidelines to inject
- **Knowledge sets** - Background knowledge from installed packages that the prompt can look up
- **Scope** - Allow and deny rules defining where this prompt can run

## Prompt Properties

| Property               | Description                                                    |
| ---------------------- | -------------------------------------------------------------- |
| `Alias`                | Unique identifier for code references                          |
| `Name`                 | Display name in the backoffice                                 |
| `Description`          | Optional description                                           |
| `Instructions`         | Prompt template text                                           |
| `ProfileId`            | Associated AI profile (optional)                               |
| `ContextIds`           | AI Contexts to inject                                          |
| `KnowledgeSetIds`      | IDs of the [knowledge sets](../../extending/knowledge-sets.md) the prompt can look up |
| `GuardrailIds`         | Guardrails to evaluate during execution                        |
| `Tags`                 | Organization tags                                              |
| `IsActive`             | Whether the prompt is available                                |
| `IncludeEntityContext` | Include entity info in system message                          |
| `IncludePersonalContext` | Add the user's [personal context](../../concepts/personal-context.md). Off by default |
| `OptionCount`          | Number of result options (0 = informational, 1 = single, 2+)   |
| `DisplayMode`          | Where the prompt is shown (`PropertyAction` or `TipTapTool`)   |
| `Scope`                | Allow/deny rules for where the prompt runs                     |

## How Prompts Work

When you execute a prompt:

1. **Template is loaded** - The prompt template is retrieved
2. **Variables are resolved** - Placeholders are replaced with values
3. **Contexts are injected** - Associated contexts add to the system message
4. **Profile is applied** - The linked profile provides model/settings
5. **Guardrails evaluated** - Pre-generate guardrails check the input
6. **Request is sent** - The AI operation executes
7. **Guardrails evaluated** - Post-generate guardrails check the response
8. **Response is logged** - Audit log captures the operation

```mermaid
graph TD
    A[Template] --> E[Assembled Request]
    B[Variables] --> E
    C[Contexts] --> E
    D[Profile] --> E
    E --> F[AI Service]
    F --> G[Response]
```

## Variable Resolution

Variables use the `{{variable}}` syntax. At execution time the template context is built from:

- Request fields from `AIPromptExecutionRequest` (`entityId`, `entityType`, `propertyAlias`, `contentTypeAlias`, `elementId`, `elementType`, `culture`, `segment`)
- Entity property values resolved from the target entity
- The special `currentValue` variable, which mirrors the value of the property identified by `propertyAlias`
- Values produced by registered runtime context contributors from any `Context` items included in the request

To pass custom data from a frontend or calling code, use the `Context` list on `AIPromptExecutionRequest` together with a runtime context contributor that maps the context items into template values. See [Template Syntax](template-syntax.md) for details.

## Prompt Scoping

Scoping controls where a prompt is allowed to run. A scope is made up of two lists:

- **Allow Rules** - Whitelist the places the prompt can be used. At least one allow rule must match for the prompt to execute.
- **Deny Rules** - Blacklist the places the prompt cannot be used. Deny rules take precedence over allow rules.

Each rule can match against content type aliases, property aliases, and/or property editor UI aliases.

{% hint style="warning" %}
A prompt with no scope (or with no allow rules) is not allowed to run anywhere. See [Scoping](scoping.md) for full details.
{% endhint %}

## Personal Context

{% hint style="info" %}
**Include Personal Context** on prompts is available from Umbraco.AI.Prompt 19.1.0.
{% endhint %}

**Include Personal Context** adds the signed-in user's own AI Contexts and resources to the prompt run. It is off by default, so existing prompts don't change. Leave it off for prompts with a fixed output format.

![The prompt editor with the Include Personal Context toggle](../../.gitbook/assets/prompt-include-personal-context.png)

The toggle is on the prompt's **Settings** view, next to **Include Entity Context**. The setting deploys with the prompt. A user's personal context never deploys. See [Personal Context](../../concepts/personal-context.md).

## Version History

Every change to a prompt creates a new version:

- View the complete history of changes
- Compare any two versions
- Rollback to a previous version
- Track who made each change

## Best Practices

- **Be specific in templates** - Clear instructions with examples and constraints (length, format, tone) produce better results.
- **Use meaningful aliases** - Use descriptive names like `summarize-article` rather than `prompt-1`, and tag by purpose.
- **Associate profiles explicitly** - Do not rely on defaults; choose the right model for the task.
- **Deactivate rather than delete** - Archive unused prompts to preserve history.

## Related

- [Template Syntax](template-syntax.md) - Variable interpolation details
- [Scoping](scoping.md) - Allow and deny rules
- [Guardrails](../../concepts/guardrails.md) - Safety and compliance rules
