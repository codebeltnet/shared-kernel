---
uid: Codebelt.SharedKernel.CoordinatedUniversalTime
example:
- *content
---
`MinValue` is `0001-01-01T00:00:00.0000000Z` on every host. Its ticks are zero and its `DateTime.Kind` is `Utc`; the local time zone does not shift this boundary.

The following example parses two ISO 8601 strings received from an external system and returns the latest one as a `DateTime` for downstream consumers. Use `FromString` when an external system hands you a UTC timestamp that still needs validation, and `CoordinatedUniversalTime.Now` for "now" snapshots.

```csharp
using System;
using Codebelt.SharedKernel;

namespace EventPublishingSample;

public static class EventTimestamps
{
    public static void Main()
    {
        DateTime latest = GetLatest("2026-01-01T12:00:00Z", "2026-01-01T14:30:00+02:00");

        Console.WriteLine(new CoordinatedUniversalTime(latest)); // 2026-01-01T12:30:00.0000000Z
        Console.WriteLine(latest.Kind);                          // Utc
    }

    public static DateTime GetLatest(string firstTimestamp, string secondTimestamp)
    {
        CoordinatedUniversalTime first = CoordinatedUniversalTime.FromString(firstTimestamp);
        CoordinatedUniversalTime second = CoordinatedUniversalTime.FromString(secondTimestamp);

        // Both values are guaranteed to be DateTimeKind.Utc and can flow into JSON or storage as DateTime.
        return first > second ? first : second;
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="8d47baeef20bee46e831df95"><a href="~/run-actions/8d47baeef20bee46e831df95/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/8d47baeef20bee46e831df95/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
