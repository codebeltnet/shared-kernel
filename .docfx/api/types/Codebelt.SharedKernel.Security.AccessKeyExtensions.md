---
uid: Codebelt.SharedKernel.Security.AccessKeyExtensions
example:
- *content
---
The following example verifies an `AccessKey` against three `CoordinatedUniversalTime` snapshots, so the result reflects the validity window and the clock-skew tolerance rather than local "now". Use `IsValid` whenever an HTTP request, a queue consumer, or a service-to-service call needs to decide whether a presented key is still trustworthy.

```csharp
using System;
using Codebelt.SharedKernel;
using Codebelt.SharedKernel.Security;

namespace KeyVerificationSample;

public static class Verifier
{
    public static void Main()
    {
        var validFrom = new DateTime(2026, 1, 1, 12, 0, 0, DateTimeKind.Utc);
        var expires = validFrom.AddHours(1);
        var key = new AccessKey(new Secret("5f4dcc3b5aa765d61d8327deb882cf99"), o =>
        {
            o.ValidFrom = validFrom;
            o.Expires = expires;
        });

        // The default tolerance extends the expiration by 30 seconds; it does not move ValidFrom.
        Console.WriteLine(key.IsValid(validFrom.AddSeconds(-1))); // False
        Console.WriteLine(key.IsValid(expires.AddSeconds(30)));   // True
        Console.WriteLine(key.IsValid(expires.AddSeconds(31)));   // False
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="3c42f645898df90b54478ab7"><a href="~/run-actions/3c42f645898df90b54478ab7/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/3c42f645898df90b54478ab7/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
