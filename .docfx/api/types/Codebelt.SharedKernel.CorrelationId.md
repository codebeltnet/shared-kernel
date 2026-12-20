---
uid: Codebelt.SharedKernel.CorrelationId
example:
- *content
---
The following example creates a `CorrelationId` from a `Guid` and from a string, and shows that both represent the same trace identifier. Use the implicit `Guid` conversion when an upstream component already produced a request id, or the string constructor when one arrives as an HTTP header.

```csharp
using System;
using Codebelt.SharedKernel;

namespace DistributedTracingSample;

public static class CorrelationProbe
{
    public static void Main()
    {
        CorrelationId upstream = Guid.Parse("3f2504e0-4f89-11d3-9a0c-0305e82c3301");
        var header = new CorrelationId("3f2504e04f8911d39a0c0305e82c3301");

        // A Guid is stored without hyphens, so it matches the value received as an HTTP header.
        Console.WriteLine(upstream.Value);     // 3f2504e04f8911d39a0c0305e82c3301
        Console.WriteLine(upstream == header); // True
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="2d972e270bc0fad4db374821"><a href="~/run-actions/2d972e270bc0fad4db374821/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/2d972e270bc0fad4db374821/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
