---
uid: Codebelt.SharedKernel.ClockSkew
example:
- *content
---
The following example expresses a 30-second clock-skew tolerance and then measures the drift between two UTC timestamps so a verifier can decide whether a token issuance time is still within the allowed margin. Use `ClockSkew.FromSeconds` or `ClockSkew.FromMinutes` to model tolerances that match the real-world clock variance between two systems.

```csharp
using System;
using Codebelt.SharedKernel;

namespace TokenIssuanceSample;

public static class ClockTolerance
{
    public static void Main()
    {
        var issuedAt = new DateTime(2026, 1, 1, 12, 0, 0, DateTimeKind.Utc);

        Console.WriteLine(IsWithinTolerance(issuedAt, issuedAt.AddSeconds(20))); // True
        Console.WriteLine(IsWithinTolerance(issuedAt, issuedAt.AddSeconds(45))); // False
    }

    public static bool IsWithinTolerance(DateTime issuedAt, DateTime verifiedAt)
    {
        ClockSkew allowed = TimeSpan.FromSeconds(30);
        DateTime issuedAtUtc = new CoordinatedUniversalTime(issuedAt);
        DateTime verifiedAtUtc = new CoordinatedUniversalTime(verifiedAt);
        TimeSpan actualSkew = (verifiedAtUtc - issuedAtUtc).Duration();

        // Either clock may be ahead, so compare the absolute drift with the configured tolerance.
        return actualSkew <= allowed;
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="76558c092b6da3bf961d21e2"><a href="~/run-actions/76558c092b6da3bf961d21e2/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/76558c092b6da3bf961d21e2/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
