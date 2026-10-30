# OpenExtract roadmap

**The simplest extraction API to build with, elegant to use and elegantly written.**

OpenExtract is a tiny extraction primitive: give it a schema, a model, and a
source; get a validated instance back. It should work beautifully out of the box
and let users precisely tailor the fine details for their use case.

Our rule: **add useful control without adding concepts users must learn.**

This is the canonical roadmap. It replaces the former beta and 2026–2028 plan;
the previous plan remains in this page's Git history. There are no delivery dates
or promises to grow into a document-processing framework.

## Starting point

Reviewed against main at `679a67f` on October 30, 2026 (package version 1.2.0).
The [1.0 reset](https://github.com/Mellow-Artificial-Intelligence/openextract/pull/261)
established the small core this roadmap builds on.

Already supported:

- `extract(schema, model, source, instructions=None, *, media_type=None) -> T`
  and its async equivalent, `extract_async`.
- Paths, path-like objects, URLs, and bytes. Inline text is passed as bytes;
  strings are paths or URLs.
- Pydantic field descriptions and validation, interpretation instructions,
  inferred media types with an explicit override, and configured Pydantic AI models.
- User-owned preprocessing and ordinary Python composition.

Input formats and schema capabilities depend on the selected model. Explicit
decision endpoints accept a narrower set of schemas and media than general
extraction. A validated result is not a guarantee of factual extraction accuracy.

## 1. Make the default experience excellent

Schema + model + source → typed result, with minimal ceremony. A new user should
have a complete example, a real input, clear provider setup, and useful extracted
fields without assembling a tutorial from several places.

**Next:** [#271 — Make the first extraction self-contained and useful](https://github.com/Mellow-Artificial-Intelligence/openextract/issues/271).
Supply a small fixture and a text-first path, align the README and landing page,
and check the example's expected field meanings. Improve defaults in response to
concrete user outcomes; focused checks support that work rather than defining a
separate evaluation product.

## 2. Make fine details easy to express

Use the schema for field meaning and validation, instructions for interpretation,
and configured models for provider behavior. Each control should be useful and
understandable on its own, without learning a configuration framework.

**Next:**

- [#272 — Show precise field and interpretation controls](https://github.com/Mellow-Artificial-Intelligence/openextract/issues/272):
  seller versus buyer, final amounts, nullable currency, validation, instructions,
  and media overrides through the existing API.
- [#273 — Document configured model settings and resolve compatibility](https://github.com/Mellow-Artificial-Intelligence/openextract/issues/273):
  verify settings propagation and dependency/provider limits, then publish a
  concrete example.

A new `model_settings` parameter is a possibility only if a demonstrated use case
cannot be served cleanly by configured models. It is not a committed feature.
The installed Pydantic AI version already exposes model defaults; compatibility
across OpenExtract's supported dependency range still needs verification.

## 3. Make customization ordinary Python

Bring preprocessing, a configured model, a partial, or a small reusable function.
Compose async calls with the application's concurrency and error-handling policy.
Keep orchestration outside the library.

**Next:** [#274 — Add preprocessing, reuse, and async composition recipes](https://github.com/Mellow-Artificial-Intelligence/openextract/issues/274).
Show complete examples that compose the existing primitive and preserve typed
results. The configured-model recipe follows #273; the other recipes can proceed
independently. Be precise about current async behavior: local file reads are
synchronous, so callers can preload or offload them when needed.

## 4. Keep the implementation elegant

Prefer small explicit functions and few layers. Within each supported provider
route, simple and customized usage should share the same extraction path and
return the same schema type. Keep sync/async behavior aligned while making real
provider differences visible.

**Next:** [#275 — Make the tiny-core design rules explicit for contributors](https://github.com/Mellow-Artificial-Intelligence/openextract/issues/275).
Document the design rules using current code, check representative contracts,
and require concrete benefit before adding an option or abstraction. No broad
refactor is required merely to satisfy a roadmap item.

## What the experience looks like

These examples use the existing API. Install the appropriate provider extra and
set its credentials first; for this example, `pip install 'openextract[openai]'`
and `OPENAI_API_KEY`. They illustrate the intended progression and were checked
against source signatures, not executed against a live provider for this roadmap.

```python
from decimal import Decimal
from functools import partial

from pydantic import BaseModel, Field
from openextract import extract


class Invoice(BaseModel):
    vendor: str = Field(description="Seller, not buyer.")
    total: Decimal = Field(description="Final amount due, including tax.")
    currency: str | None = Field(
        description="Three-letter currency code, or null if unclear."
    )


source = b"Seller: Acme\nTotal due: 120.00 USD"

# The default experience.
invoice = extract(Invoice, "openai:gpt-5", source)

# Tailor interpretation; the result is still an Invoice.
invoice = extract(
    Invoice,
    "openai:gpt-5",
    source,
    instructions="Preserve names exactly. Do not guess ambiguous currency.",
)

# Reuse the same primitive with ordinary Python.
extract_invoice = partial(
    extract,
    Invoice,
    "openai:gpt-5",
    instructions="Preserve names exactly.",
)
invoice = extract_invoice(source=source, media_type="text/plain")
```

## Scope and completion

The five linked issues are the actionable work for this roadmap. Each records
current behavior, a bounded change, acceptance criteria, and dependencies. The
foundation already exists, so much of the remaining work makes that foundation
clear and usable rather than adding runtime features.

Start with the first extraction and fine-details examples; model-settings
verification feeds the configured-model composition example. Contributor guidance
can proceed alongside them. Completion means users can follow this progression
with working examples and contributors can preserve the small implementation.

The old plan's CLI, built-in batching, sessions, rich result envelopes,
citations/confidence, retry framework, plugin ecosystem, and orchestration are
not commitments of this roadmap. It also does not silently reinstate protections
or APIs removed by the 1.0 reset. Historical issues describe their historical
scope; they are not the current task list. New proposals should demonstrate a
specific user need and fit the tiny primitive before joining this roadmap.
