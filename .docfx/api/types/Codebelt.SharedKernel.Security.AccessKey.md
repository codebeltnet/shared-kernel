---
uid: Codebelt.SharedKernel.Security.AccessKey
example:
- *content
---
The following example issues an `AccessKey` from a `Secret` and a 90-day `TimeToLive`, then reports the resulting secret material and the validity window so an issuer can confirm what was handed to the caller. Use `AccessKey.Issue` whenever you need both the secret and the bounded validity period on the same value object.

```csharp
using System;
using Codebelt.SharedKernel;
using Codebelt.SharedKernel.Security;

namespace KeyIssuanceSample;

public static class KeyIssuer
{
    public static void Main()
    {
        var secret = new Secret("5f4dcc3b5aa765d61d8327deb882cf99");
        AccessKey key = AccessKey.Issue(secret, TimeToLive.FromDays(90));

        // All values are observable on the issued AccessKey and can flow into the caller response.
        Console.WriteLine(key.Secret);                               // 5f4dcc3b5aa765d61d8327deb882cf99
        Console.WriteLine((key.Expires - key.ValidFrom).TotalDays); // 90
        Console.WriteLine(key.IsValid());                            // True
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="bd37fd16de66d7bd2bd0ddcf"><a href="~/run-actions/bd37fd16de66d7bd2bd0ddcf/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/bd37fd16de66d7bd2bd0ddcf/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
