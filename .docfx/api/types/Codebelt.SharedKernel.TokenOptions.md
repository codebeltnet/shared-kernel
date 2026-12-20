---
uid: Codebelt.SharedKernel.TokenOptions
example:
- *content
---
The following example loosens the `Token` validation rules so a developer-supplied 20-character string can be accepted as a token during local testing. Use `TokenOptions` whenever a `Token` consumer has constraints that differ from the default window of 32 to 128 characters or the requirement of more than four distinct characters.

```csharp
using System;
using Codebelt.SharedKernel;

namespace DeveloperEnvironmentSample;

public static class TestTokenFactory
{
    public static void Main()
    {
        Token token = CreateDevelopmentToken("local-dev-token-0001");

        Console.WriteLine(token.Value);        // local-dev-token-0001
        Console.WriteLine(token.Value.Length); // 20
    }

    public static Token CreateDevelopmentToken(string candidate)
    {
        return new Token(candidate, ConfigureDevelopment);
    }

    private static void ConfigureDevelopment(TokenOptions options)
    {
        options.MinimumLength = 16;
        options.MaximumLength = 64;
        options.MaximumCharacterFrequency = 0; // Zero disables the character-distribution rule.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="70744da59b0db68616af601c"><a href="~/run-actions/70744da59b0db68616af601c/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/70744da59b0db68616af601c/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
