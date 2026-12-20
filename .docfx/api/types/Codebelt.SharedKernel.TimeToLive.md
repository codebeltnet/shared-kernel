---
uid: Codebelt.SharedKernel.TimeToLive
example:
- *content
---
The following example chooses a lifespan for each product tier and compares the two to decide which one grants a longer validity window. Use the `FromMinutes`, `FromHours`, `FromDays`, `FromMonths`, or `FromYears` factories to model lifespans in the unit that fits the product; the implicit `TimeSpan` conversion lets you treat the value as a normal span whenever you need to.

```csharp
using System;
using Codebelt.SharedKernel;

namespace TokenIssuanceSample;

public static class LifespanPolicy
{
    public static void Main()
    {
        TimeToLive premium = ChooseLifespan("premium");
        TimeToLive standard = ChooseLifespan("standard");

        Console.WriteLine(premium);            // 365.00:00:00
        Console.WriteLine(standard);           // 30.00:00:00
        Console.WriteLine(premium > standard); // True

        // Implicit conversion to TimeSpan lets the duration flow into existing APIs that expect a span.
        var issuedAt = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc);
        Console.WriteLine(issuedAt.Add(standard).ToString("yyyy-MM-dd")); // 2026-01-31
    }

    public static TimeToLive ChooseLifespan(string tier)
    {
        return tier == "premium"
            ? TimeToLive.FromDays(365)
            : TimeToLive.FromDays(30);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="780cd8437940577bf55cfb41"><a href="~/run-actions/780cd8437940577bf55cfb41/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/780cd8437940577bf55cfb41/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
