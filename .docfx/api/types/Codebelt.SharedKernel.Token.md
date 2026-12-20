---
uid: Codebelt.SharedKernel.Token
example:
- *content
---
The following example constructs a `Token` from a 32-character hex string that satisfies the default minimum length, maximum length, and character-distribution rules, and shows that a value of one repeated character is rejected. Use the optional `TokenOptions` delegate when the supplied value needs bounds or character-distribution rules that differ from the defaults.

```csharp
using System;
using Codebelt.SharedKernel;

namespace ApiKeySample;

public static class TokenProbe
{
    public static void Main()
    {
        Console.WriteLine(IsAcceptable("5f4dcc3b5aa765d61d8327deb882cf99")); // True
        Console.WriteLine(IsAcceptable(new string('a', 32)));                // False
    }

    public static bool IsAcceptable(string candidate)
    {
        try
        {
            // The default TokenOptions require 32-128 characters and more than four distinct ones.
            _ = new Token(candidate);
            return true;
        }
        catch (ArgumentException)
        {
            return false;
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="c5980ab9bba5eff9f42a54cc"><a href="~/run-actions/c5980ab9bba5eff9f42a54cc/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/c5980ab9bba5eff9f42a54cc/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
