---
uid: Codebelt.SharedKernel.Security.Secret
example:
- *content
---
The following example constructs a `Secret` from a 32-character hex string and uses its UTF-8 byte representation as the key of an HMAC-SHA256 signature. Use the implicit `Guid` conversion when an upstream system hands you a request id, or the implicit `string` conversion when the secret arrives as a header value.

```csharp
using System;
using System.Security.Cryptography;
using System.Text;
using Codebelt.SharedKernel.Security;

namespace CryptographySample;

public static class RequestSigner
{
    public static void Main()
    {
        var secret = new Secret("5f4dcc3b5aa765d61d8327deb882cf99");
        byte[] signature = Sign(secret, "GET /orders/42");

        Console.WriteLine(secret.ToByteArray().Length);                 // 32
        Console.WriteLine(Verify(secret, "GET /orders/42", signature)); // True
        Console.WriteLine(Verify(secret, "GET /orders/43", signature)); // False
    }

    private static byte[] Sign(Secret secret, string message)
    {
        return HMACSHA256.HashData(secret.ToByteArray(), Encoding.UTF8.GetBytes(message));
    }

    private static bool Verify(Secret secret, string message, byte[] signature)
    {
        return CryptographicOperations.FixedTimeEquals(Sign(secret, message), signature);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="762b48327a4248c50a8ea66a"><a href="~/run-actions/762b48327a4248c50a8ea66a/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/762b48327a4248c50a8ea66a/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
