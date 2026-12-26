---
description: >-
    Add your own memory spaces and save checks to Agent Memory, and react to memory notifications.
---

# Extending Agent Memory

Agent memory has three extension points. A memory space resolver decides where a run keeps its memories. A save check decides whether a new memory is saved, held, or refused. Notifications tell your code when a memory changes.

{% hint style="info" %}
Memory spaces and save checks are available from Umbraco.AI.Agent 17.6.0.
{% endhint %}

For what memory is and how users see it, see [Agent Memory](memory.md).

## Memory Spaces

A memory space is a place that memories are kept and loaded from. A space has a type, a key, and for one built-in type an agent.

{% code title="AIMemorySpace" %}

```csharp
public sealed record AIMemorySpace(
    string SpaceType,
    Guid SpaceKey,
    Guid? AgentId = null,
    string? DisplayName = null);
```

{% endcode %}

The Agent package owns two space types, in `AIMemorySpaceTypes`:

| Constant                      | Value        | Space                                        |
| ----------------------------- | ------------ | -------------------------------------------- |
| `AIMemorySpaceTypes.User`      | `user`       | "About you". The key is the user's key.      |
| `AIMemorySpaceTypes.UserAgent` | `user-agent` | Agent memory: one user's memories for one agent. The key is the user's key. |

Copilot Workspace adds `project` and `conversation` spaces with its own resolver. A space type that no installed resolver owns returns a 404 from the memory API.

Each run reads "About you" plus exactly one space. The space comes from the resolvers.

### Create a Resolver

Implement `IAIMemorySpaceResolver`.

{% code title="IAIMemorySpaceResolver" %}

```csharp
public interface IAIMemorySpaceResolver
{
    IReadOnlyCollection<string> SpaceTypes { get; }

    Task<AIMemorySpace?> ResolveSpaceAsync(AIMemorySpaceRunContext context, CancellationToken cancellationToken = default);

    Task<bool> CanReadSpaceAsync(AIMemorySpace space, Guid userKey, CancellationToken cancellationToken = default);

    Task<bool> CanWriteSpaceAsync(AIMemorySpace space, Guid userKey, CancellationToken cancellationToken = default);
}
```

{% endcode %}

| Member               | Description                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| `SpaceTypes`         | The space types this resolver owns. It answers access for them, and no other resolver may.                   |
| `ResolveSpaceAsync`  | Return the space for a run, or `null` to pass to the next resolver.                                          |
| `CanReadSpaceAsync`  | Whether a user can read the memories in a space of an owned type.                                            |
| `CanWriteSpaceAsync` | Whether a user can change or delete the memories in a space of an owned type.                                |

`AIMemorySpaceRunContext` gives the resolver the run:

| Property         | Description                                                          |
| ---------------- | -------------------------------------------------------------------- |
| `AgentId`        | The agent that is running.                                           |
| `UserKey`        | The signed-in user, or `null` when the run has no user.              |
| `RuntimeContext` | The run's runtime context, which carries the values a resolver reads. |

{% code title="TeamMemorySpaceResolver.cs" %}

```csharp
using Umbraco.AI.Agent.Core.Memory;

public class TeamMemorySpaceResolver : IAIMemorySpaceResolver
{
    public const string TeamSpaceType = "team";

    public IReadOnlyCollection<string> SpaceTypes { get; } = [TeamSpaceType];

    public Task<AIMemorySpace?> ResolveSpaceAsync(
        AIMemorySpaceRunContext context,
        CancellationToken cancellationToken = default)
    {
        // Claim the run when it belongs to a team.
        if (context.RuntimeContext.TryGetValue<Guid>("MyPackage.TeamId", out var teamId)
            && teamId != Guid.Empty)
        {
            return Task.FromResult<AIMemorySpace?>(new AIMemorySpace(TeamSpaceType, teamId));
        }

        return Task.FromResult<AIMemorySpace?>(null);
    }

    public Task<bool> CanReadSpaceAsync(AIMemorySpace space, Guid userKey, CancellationToken cancellationToken = default)
        => Task.FromResult(space.SpaceType == TeamSpaceType); // Check team membership here.

    public Task<bool> CanWriteSpaceAsync(AIMemorySpace space, Guid userKey, CancellationToken cancellationToken = default)
        => Task.FromResult(false); // Only team owners can change memories.
}
```

{% endcode %}

### Register a Resolver

Resolvers run in order, and the first one that claims the run wins. The built-in `UserAgentMemorySpaceResolver` is registered last as the fallback. Insert your resolver before it.

{% code title="MemorySpaceComposer.cs" %}

```csharp
using Umbraco.AI.Agent.Core.Memory;
using Umbraco.AI.Agent.Extensions;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public class MemorySpaceComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.AIMemorySpaceResolvers()
            .InsertBefore<UserAgentMemorySpaceResolver, TeamMemorySpaceResolver>();
}
```

{% endcode %}

## Save Checks

A save check looks at a memory before it is saved. The built-in checks hold text that looks like it came from outside content or that reads like an instruction. A check never blocks the chat.

### Create a Check

Implement `IAIMemorySaveCheck`.

{% code title="IAIMemorySaveCheck" %}

```csharp
public interface IAIMemorySaveCheck
{
    Task<AIMemorySaveCheckResult?> CheckSaveAsync(AIMemorySaveCheckContext context, CancellationToken cancellationToken = default);
}
```

{% endcode %}

`AIMemorySaveCheckContext` holds what the check looks at:

| Property         | Description                                                                         |
| ---------------- | ----------------------------------------------------------------------------------- |
| `Text`           | The text the agent wants to save.                                                   |
| `Space`          | The `AIMemorySpace` the text is going to.                                           |
| `OutsideContent` | What this turn read that the user didn't type, such as tool results and attachments. |
| `UserText`       | What the user typed this turn.                                                      |

Return one of these answers from `AIMemorySaveCheckResult`, or `null` for no opinion:

| Answer                                      | Outcome                                           |
| ------------------------------------------- | ------------------------------------------------- |
| `AIMemorySaveCheckResult.Saved`             | The text can be saved.                            |
| `AIMemorySaveCheckResult.Held(reason)`      | The text is held until a person keeps it.         |
| `AIMemorySaveCheckResult.NotSaved(reason)`  | The text is refused and no later check runs.      |

The strictest answer across all checks wins: not saved, then held, then saved.

{% code title="ProjectCodeNameCheck.cs" %}

```csharp
using Umbraco.AI.Agent.Core.Memory;

public class ProjectCodeNameCheck : IAIMemorySaveCheck
{
    public Task<AIMemorySaveCheckResult?> CheckSaveAsync(
        AIMemorySaveCheckContext context,
        CancellationToken cancellationToken = default)
    {
        AIMemorySaveCheckResult? result = context.Text.Contains("Project Falcon", StringComparison.OrdinalIgnoreCase)
            ? AIMemorySaveCheckResult.Held("code-name")
            : null;

        return Task.FromResult(result);
    }
}
```

{% endcode %}

### Register a Check

{% code title="MemorySaveCheckComposer.cs" %}

```csharp
using Umbraco.AI.Agent.Core.Memory;
using Umbraco.AI.Agent.Extensions;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public class MemorySaveCheckComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.AIMemorySaveChecks()
            .Append<ProjectCodeNameCheck>();
}
```

{% endcode %}

The collection is ordered. The built-in checks are `AIMemoryRulesCheck` first, then `DecisionMemorySaveCheck`. Use `InsertBefore<AIMemoryRulesCheck, MyCheck>()` to run a check earlier.

`DecisionMemorySaveCheck` sends the memory text to the default Decision profile when the Decision feature is on and a profile is set. It gives no opinion when either is missing or the call fails. See [Agent Memory](memory.md#data-protection).

## Notifications

The memory service publishes these notifications. They live in the `Umbraco.AI.Agent.Core.Memory` namespace.

| Notification                  | Published                                                                        | Cancelable |
| ----------------------------- | -------------------------------------------------------------------------------- | ---------- |
| `AIMemorySavingNotification`  | Before a memory is saved, edited, moved, kept, restored, or forgotten            | Yes        |
| `AIMemorySavedNotification`   | After a memory is saved, edited, moved, kept, restored, or forgotten             | No         |
| `AIMemoryDeletingNotification` | Before a memory is deleted                                                      | Yes        |
| `AIMemoryDeletedNotification` | After a memory is deleted                                                        | No         |

The saving and saved notifications carry the `AIMemory` in `Entity`. The deleting and deleted notifications carry the memory's id in `EntityId`.

{% hint style="info" %}
Bulk deletes publish no notifications and can't be cancelled. This covers deleting a user's memories, deleting an agent, deleting a project or chat, and erasing a user's AI data.
{% endhint %}

{% code title="MemoryNotificationComposer.cs" %}

```csharp
using Umbraco.AI.Agent.Core.Memory;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;
using Umbraco.Cms.Core.Events;
using Umbraco.Cms.Core.Notifications;

public class MemoryNotificationComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.AddNotificationAsyncHandler<AIMemorySavingNotification, MemoryConfidentialHandler>();
}

public class MemoryConfidentialHandler : INotificationAsyncHandler<AIMemorySavingNotification>
{
    public Task HandleAsync(AIMemorySavingNotification notification, CancellationToken cancellationToken)
    {
        if (notification.Entity.Text.Contains("confidential", StringComparison.OrdinalIgnoreCase))
        {
            notification.Cancel = true;
            notification.Messages.Add(new EventMessage(
                "Memory",
                "Memories can't mention confidential material.",
                EventMessageType.Error));
        }

        return Task.CompletedTask;
    }
}
```

{% endcode %}

See [Notifications](../../extending/notifications/README.md) for how cancelable and stateful notifications work.

## Related

* [Agent Memory](memory.md) - What memory is and how it works
* [Notifications](../../extending/notifications/README.md) - Notification overview
