# ai-guide.md

**Universal Specification for AI-Native Resources**

A structured documentation format that enables AI agents to locate necessary implementation details in minimal tokens. Rather than requiring agents to parse extensive documentation and infer appropriate actions, ai-guide.md provides direct mappings between user intent and implementation.

## Overview

ai-guide.md prioritizes **intent-to-action mappings** over comprehensive reference material. An AI agent should be able to answer "how do I accomplish X?" with minimal context window usage.

### Core Components

- **Action Reference**: Direct mapping from user intent to specific implementation
- **Common Patterns**: Pre-composed sequences for typical multi-step workflows  
- **Mental Models**: Concise explanations of system behavior and constraints
- **Known Issues**: Critical failure modes and common implementation errors

## Quick Start

Create an `ai-guide.md` file in your repository root or at `/.well-known/ai-guide.md`:

```markdown
# ai-guide.md - [Your Resource Name]

## Action Reference
- Need to [outcome]? → [specific action/endpoint/function]
- Need to [outcome]? → [specific action/endpoint/function]

## Common Patterns
1. [Use case name]: [step 1] + [step 2] + [step 3]
2. [Use case name]: [step 1] + [step 2]

## Mental Model
[One sentence explaining how this actually works]

## Known Issues
- Don't [common mistake]: [why/consequence]
- Always [required step]: [why]

## Examples
```[language]
[Minimal working code that runs immediately]
```
```

## Example Implementation

Here's a real-world example for a payment API:

```markdown
# ai-guide.md - PaymentAPI

## Action Reference
- Need to create payment? → POST /payments with {amount, currency, customer_id}
- Need to refund? → POST /payments/{id}/refund with {amount}
- Need to check status? → GET /payments/{id}
- Need payment history? → GET /customers/{id}/payments?limit=50

## Common Patterns
1. Simple checkout: create customer + create payment + confirm
2. Subscription: create customer + attach payment method + create subscription
3. Refund flow: get payment + verify refundable + create refund + notify customer

## Mental Model
All payments are two-phase: create (reserves) then confirm (captures). 
Refunds are async and may take 5-10 days. Always webhook for final status.

## Known Issues
- Don't create payment without idempotency key: duplicate charges possible
- Always verify webhook signatures: prevents spoofing
- Never store raw card numbers: use tokens from client-side SDK
- Amount must be in cents: $10.00 = 1000

## Examples
```javascript
const payment = await api.post('/payments', {
  amount: 1000, // $10.00
  currency: 'usd',
  customer_id: 'cus_123',
  idempotency_key: uuid()
});

await api.post(`/payments/${payment.id}/confirm`);
```
```

## Why ai-guide.md?

AI agents currently expend significant context window capacity parsing documentation designed for human consumption. This specification addresses that by:

- **Token Efficiency**: Optimized for machine parsing rather than human narrative flow
- **Pattern Prioritization**: Documents frequently-used operations rather than all possible operations  
- **Explicit Failure Modes**: Surfaces known issues at specification level rather than through discovery
- **Direct Mapping**: Provides paths from desired outcome to implementation without architectural explanations

## Standard Locations

| Resource Type | Location | Example |
|--------------|----------|---------|
| Web APIs/SaaS | `/.well-known/ai-guide.md` | `https://api.example.com/.well-known/ai-guide.md` |
| Code Repositories | `/ai-guide.md` (root) | `repo/ai-guide.md` |
| npm Packages | `package.json` metadata | `"aiGuide": "./ai-guide.md"` |
| Python Packages | `pyproject.toml` URL | `[project.urls] "AI Guide" = "..."` |

## Discovery Mechanisms

### robots.txt (Recommended)
```
User-agent: *
Disallow: /admin

# AI Agent Resources
AI-Guide: /.well-known/ai-guide.md
```

### HTTP Headers
```
Link: </.well-known/ai-guide.md>; rel="ai-guide"
X-AI-Guide: /.well-known/ai-guide.md
```

### HTML Meta Tag
```html
<link rel="ai-guide" href="/.well-known/ai-guide.md" />
```

## Implementation Steps

1. **Identify common operations**: List the most frequently performed operations with your resource
2. **Create direct mappings**: Map each operation to the specific code, endpoint, or function required
3. **Document multi-step patterns**: Capture sequential operations that users typically perform together
4. **List failure modes**: Document the most common implementation errors and their consequences
5. **Provide working example**: Include one complete, executable example

## Design Principles

**Do:**
- Focus on frequent operations over comprehensive coverage
- Provide executable, minimal code examples
- Document actual usage patterns from production
- Include edge cases discovered through debugging
- Keep examples up-to-date with current best practices

**Don't:**
- Attempt to document every possible feature
- Replicate full API reference documentation
- Include theoretical capabilities that are rarely used
- Add narrative explanations of architecture
- Treat as replacement for comprehensive documentation

## Full Specification

For the complete technical specification, discovery mechanisms, and reference implementations, visit:

**[https://ai-guide.md](https://ai-guide.md)**

## FAQ

**Q: Should existing documentation be replaced?**  
A: No. ai-guide.md serves as a quick-reference specification for AI agents, analogous to a reference card that accompanies full documentation.

**Q: How does this differ from AGENTS.md?**  
A: AGENTS.md specifies project-specific coding conventions and development workflows. ai-guide.md provides usage specifications for resources (APIs, libraries, databases).

**Q: How much detail should be included?**  
A: Include enough detail for an AI agent to implement the operation without additional context. Test with actual AI agents and refine based on their performance.

**Q: Can multiple ai-guide.md files coexist?**  
A: Yes. Large projects may include one specification at the repository root and domain-specific specifications in subdirectories.

## Contributing

ai-guide.md is an open specification with no vendor dependencies or specialized tooling required. It's plain Markdown that significantly improves AI agent effectiveness.

To contribute implementations or suggest improvements to the specification, see the full documentation at [https://ai-guide.md](https://ai-guide.md).

## License

This specification is released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) - dedicated to the public domain.

---

**Ready to make your resource AI-native?** Start with the template above, or browse existing implementations to see ai-guide.md in production environments.