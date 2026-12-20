---
uid: Codebelt.SharedKernel.Security.AccessKeyOptions
example:
- *content
---
The following example configures an `AccessKey` with a custom `DesiredTolerance` and a bounded validity window through the `AccessKeyOptions` delegate, and shows that an inverted window is rejected. Use `AccessKeyOptions` whenever the default `CoordinatedUniversalTime.MinValue` / `MaxValue` / 30-second tolerance is not appropriate for the issuing system.

```csharp
using System;
using Codebelt.SharedKernel.Security;

namespace KeyIssuanceSample;

public static class OptionsFactory
{
    public static void Main()
    {
        var secret = new Secret("5f4dcc3b5aa765d61d8327deb882cf99");
        var validFrom = new DateTime(2026, 1, 1, 12, 0, 0, DateTimeKind.Utc);

        var key = new AccessKey(secret, o => ConfigureHourly(o, validFrom));
        Console.WriteLine(key.Expires - key.ValidFrom); // 01:00:00
        Console.WriteLine(key.DesiredTolerance);        // 00:01:00

        try
        {
            _ = new AccessKey(secret, o =>
            {
                o.ValidFrom = validFrom;
                o.Expires = validFrom.AddHours(-1);
            });
        }
        catch (ArgumentException)
        {
            Console.WriteLine("A key cannot expire before it becomes valid.");
        }
    }

    private static void ConfigureHourly(AccessKeyOptions options, DateTime validFrom)
    {
        options.ValidFrom = validFrom;
        options.Expires = validFrom.AddHours(1);
        options.DesiredTolerance = TimeSpan.FromMinutes(1);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="12ee19de037d7cdc67099f3f"><a href="~/run-actions/12ee19de037d7cdc67099f3f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/12ee19de037d7cdc67099f3f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
