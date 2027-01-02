# Awesome Agentic Commerce: Protocols, Payments and Tools (2026) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the protocols, SDKs, payment providers, open source implementations, research and current developments behind agentic commerce: AI agents that discover, compare and buy on behalf of people and businesses ([what is agentic commerce?](https://www.agentic-commerce.sh/en/guides/what-is-agentic-commerce/)). Updated daily. Vendor-neutral: it covers protocols, payments, agents, research and standards, not shop systems.

Every protocol entry links to its specification, repository, licence and released version, and was checked against the published sources on **2026-12-28**. The list is generated from the data behind [agentic-commerce.sh](https://www.agentic-commerce.sh/), where each protocol has a full profile with an example flow and sources. Last updated: **2026-12-30**.

## Contents

- [Start here](#start-here)
- [Protocols](#protocols)
- [SDKs](#sdks)
- [Reference implementations and test suites](#reference-implementations-and-test-suites)
- [Payments for agents](#payments-for-agents)
- [Agent identity and verification](#agent-identity-and-verification)
- [Shopping agents and assistants](#shopping-agents-and-assistants)
- [Open source experiments](#open-source-experiments)
- [Research, benchmarks and data](#research-benchmarks-and-data)
- [Tools for merchants](#tools-for-merchants)
- [Standards bodies and communities](#standards-bodies-and-communities)
- [Recent developments](#recent-developments)
- [Books and long reads](#books-and-long-reads)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## Start here

- [What is agentic commerce?](https://www.agentic-commerce.sh/en/guides/what-is-agentic-commerce/) - Definition, a purchase in three steps and current examples.
- [UCP, MCP and ACP compared: Choosing protocols for your shop](https://www.agentic-commerce.sh/en/guides/ucp-mcp-acp-comparison/) - Which protocol does which job in a shop.
- [How do agentic checkout and payments work?](https://www.agentic-commerce.sh/en/guides/agentic-checkout-and-payments/) - How an agent checks out and pays.
- [Agentic commerce examples from the US, Europe and Asia](https://www.agentic-commerce.sh/en/guides/agentic-commerce-examples/) - Real cases by region, with market and status.
- [Which AI shopping agents are available in the US, UK, Canada and Australia?](https://www.agentic-commerce.sh/en/guides/ai-shopping-agents-by-country/) - What agents can buy and pay for in the US, UK, Canada, Australia and Asia.
- [Which AI shopping agents are available in Germany and Europe?](https://www.agentic-commerce.sh/en/guides/ai-shopping-agents-in-germany/) - Which assistants shop in Germany and Europe, and how they pay.
- [Which payment providers support purchases by AI agents?](https://www.agentic-commerce.sh/en/guides/payment-providers-for-agent-purchases/) - Card networks and payment providers for agent purchases compared.
- [How can merchants verify an AI agent’s identity at checkout?](https://www.agentic-commerce.sh/en/guides/tell-shopping-agents-from-bots/) - Which agents sign their requests, who checks them and which rules a shop sets.
- [Agentic commerce statistics 2026: What do the numbers show?](https://www.agentic-commerce.sh/en/guides/agentic-commerce-statistics/) - Key figures with source and date.
- [Agentic Commerce Compass](https://www.agentic-commerce.sh/en/compass/) · Compare protocol deployments, agents and adoption with linked sources.
- [Glossary](https://www.agentic-commerce.sh/en/glossary/) - Agentic commerce terms from A to Z.
- [AI Bestseller List](https://www.agentic-commerce.sh/en/ai-bestseller-list/) - Which retailers AI assistants name for purchase questions, measured monthly.
- [State of Agentic Commerce](https://www.agentic-commerce.sh/en/research/) - Monthly launch data, source overlap across four assistants, reusable charts and eight retailer case studies.
- [Agentic commerce tracker](https://www.agentic-commerce.sh/en/tracker/) - Launches, pilots and rules by company, route and status.

## Protocols

### Commerce & checkout

| Protocol | Status | Specification | Source | Licence | Profile |
| --- | --- | --- | --- | --- | --- |
| **ACP** · Agentic Commerce Protocol | Beta · Snapshot 2026-04-17 | [Spec](https://www.agenticcommerce.dev/docs) | [Repo](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) | Apache-2.0 for the official repository; check community libraries separately. | [Profile](https://www.agentic-commerce.sh/en/protocols/acp/) |
| **UCP** · Universal Commerce Protocol | Released · v2026-08-25 | [Spec](https://ucp.dev/specification/overview/) | [Repo](https://github.com/Universal-Commerce-Protocol/ucp) | Apache-2.0 | [Profile](https://www.agentic-commerce.sh/en/protocols/ucp/) |
| **VRP** · Vacation Rental Protocol | v0.1 · well-known URI provisionally registered with IANA | [Spec](https://vacationrentalprotocol.com) | [Repo](https://github.com/vacationrentalprotocol/vrp-spec) | CC0-1.0 | – |

### Mandates, identity & customer access

| Protocol | Status | Specification | Source | Licence | Profile |
| --- | --- | --- | --- | --- | --- |
| **AP2** · Agent Payments Protocol | Released · 0.2.0 | [Spec](https://ap2-protocol.org/) | [Repo](https://github.com/google-agentic-commerce/AP2) | Apache-2.0 | [Profile](https://www.agentic-commerce.sh/en/protocols/ap2/) |
| **Visa TAP** · Trusted Agent Protocol | Documented · Official sample | [Spec](https://developer.visa.com/docs/trusted-agent-protocol/trusted-agent-protocol-specifications) | [Repo](https://github.com/visa/trusted-agent-protocol) | Visa Developer Center Terms and TAP Product Terms; not licensed under MIT or Apache. | [Profile](https://www.agentic-commerce.sh/en/protocols/tap/) |
| **Verifiable Intent** · Verifiable Intent | Draft v0.1 · Reference SDK alpha | [Spec](https://verifiableintent.dev/) | [Repo](https://github.com/agent-intent/verifiable-intent) | Apache-2.0 | [Profile](https://www.agentic-commerce.sh/en/protocols/verifiable-intent/) |
| **Poppy** · Personal Agent Protocol | Released · 1.0 | [Spec](https://personalagentprotocol.org/docs/1.0/spec) | [Repo](https://github.com/personal-agent-protocol/personal-agent-protocol) | Apache-2.0 for the specification and documentation; trademarks, logos and design are excluded. Datalayer community SDKs: BSD-3-Clause. | [Profile](https://www.agentic-commerce.sh/en/protocols/poppy/) |
| **PACT** · Personal Agent Consent & Trust | Early project · A2A extension | [Spec](https://openpactprotocol.org/) | [Repo](https://github.com/openpactprotocol/openpactprotocol) | Apache-2.0 | [Profile](https://www.agentic-commerce.sh/en/protocols/pact/) |

### Machine payments

| Protocol | Status | Specification | Source | Licence | Profile |
| --- | --- | --- | --- | --- | --- |
| **x402** · x402 Payment Protocol | Specification family v2 | [Spec](https://x402.org/) | [Repo](https://github.com/x402-foundation/x402) | Apache-2.0 | [Profile](https://www.agentic-commerce.sh/en/protocols/x402/) |
| **MPP** · Machine Payments Protocol | Active draft · HTTP Payment | [Spec](https://mpp.dev/) | [Repo](https://github.com/tempoxyz/mpp-specs) | Repository specifications: CC0 1.0; repository tooling: MIT OR Apache-2.0. IETF documents follow IETF Trust rules; SDKs use their respective package licences. | [Profile](https://www.agentic-commerce.sh/en/protocols/mpp/) |
| **L402** · Lightning based API payments and authentication | Specification with published JavaScript SDKs | [Spec](https://github.com/lightninglabs/L402) | [Repo](https://github.com/lightninglabs/L402) | L402sdk: MIT OR Apache-2.0. Terms for the specification and other implementations are in their respective repositories. | [Profile](https://www.agentic-commerce.sh/en/protocols/l402/) |
| **ATXP** · Agent Transaction Protocol | SDKs and integrations | [Spec](https://github.com/atxp-dev) | [Repo](https://github.com/atxp-dev/sdk) | MIT for SDK and integration packages; separate service terms apply to the hosted service. | [Profile](https://www.agentic-commerce.sh/en/protocols/atxp/) |

### Transport & tools

| Protocol | Status | Specification | Source | Licence | Profile |
| --- | --- | --- | --- | --- | --- |
| **MCP** · Model Context Protocol | Revision 2026-07-28 | [Spec](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) | [Repo](https://github.com/modelcontextprotocol/modelcontextprotocol) | Transition from MIT to Apache-2.0: new code and specification contributions use Apache-2.0; older contributions not yet relicensed remain MIT. Documentation outside the specification: CC-BY-4.0. SDKs have their own licence files. | [Profile](https://www.agentic-commerce.sh/en/protocols/mcp/) |
| **A2A** · Agent2Agent Protocol | Released · v1.0.1 | [Spec](https://a2a-protocol.org/) | [Repo](https://github.com/a2aproject/A2A) | Apache-2.0 for the protocol repository; check SDK licences separately. | [Profile](https://www.agentic-commerce.sh/en/protocols/a2a/) |
| **WebMCP** · structured browser tools | Experimental · Community Group Draft | [Spec](https://webmachinelearning.github.io/webmcp/) | [Repo](https://github.com/webmachinelearning/webmcp) | Specification: W3C Community Contributor License Agreement (CLA); check implementations separately. | [Profile](https://www.agentic-commerce.sh/en/protocols/webmcp/) |

### Experience & interface

| Protocol | Status | Specification | Source | Licence | Profile |
| --- | --- | --- | --- | --- | --- |
| **AXP** · Agentic Experience Protocol | Early project · README version 2026-01-13 | [Spec](https://github.com/agentic-commerce-lab/AXP-protocol) | [Repo](https://github.com/agentic-commerce-lab/AXP-protocol) | The README states Apache-2.0; check the precise licence scope before redistribution. | [Profile](https://www.agentic-commerce.sh/en/protocols/axp/) |
| **MCP Apps** · MCP Apps Extension | Stable specification · 2026-01-26 | [Spec](https://modelcontextprotocol.io/extensions/apps/overview) | [Repo](https://github.com/modelcontextprotocol/ext-apps) | Repository transitioning from MIT to Apache-2.0; some older contributions remain MIT. Documentation outside the specification: CC-BY-4.0. Package metadata still lists MIT; consult the licence files of the release used. | [Profile](https://www.agentic-commerce.sh/en/protocols/mcp-apps/) |

## SDKs

Official and maintained community SDKs, as listed in each protocol profile.

**ACP**

- [Official specification](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/tree/main/spec/2026-04-17) -  · official
- [Svix ACP Models](https://github.com/svix/agentic-commerce-protocol) - TypeScript, Python, Rust, Ruby, Go, Java, Kotlin · `agentic-commerce-protocol`
- [Shopbridge PHP](https://github.com/shopbridge/shopbridge-php) - PHP · `shopbridge/shopbridge-php`

**UCP**

- [UCP JavaScript SDK](https://github.com/Universal-Commerce-Protocol/js-sdk) - TypeScript, JavaScript · `@ucp-js/sdk` · official
- [UCP Python SDK](https://github.com/Universal-Commerce-Protocol/python-sdk) - Python · `ucp-sdk` · official
- [UCP PHP SDK · Core](https://github.com/agentic-commerce-alliance/ucp-php-sdk-core) - PHP · `ucp-php-sdk/core`
- [UCP PHP SDK · Symfony bundle](https://github.com/agentic-commerce-alliance/ucp-php-sdk-symfony-bundle) - PHP · `ucp-php-sdk/symfony-bundle`

**AP2**

- [AP2 Python reference SDK](https://github.com/google-agentic-commerce/AP2/blob/main/code/sdk/python/ap2/sdk/README.md) - Python · `code/sdk/python/ap2` · official

**Visa TAP**

- [Visa TAP sample system](https://github.com/visa/trusted-agent-protocol) - Python, JavaScript · official

**Verifiable Intent**

- [Verifiable Intent Python](https://github.com/agent-intent/verifiable-intent) - Python · `verifiable-intent` · official

**x402**

- [x402 reference implementations](https://github.com/x402-foundation/x402) - TypeScript, Python, Go · `@x402/core; x402; github.com/x402-foundation/x402/go/v2` · official
- [x402 Java](https://github.com/x402-foundation/x402/tree/main/java) - Java · `org.x402:x402:1.0.0-SNAPSHOT` · official

**MPP**

- [mppx](https://github.com/wevm/mppx) - TypeScript · `mppx` · official
- [pympp](https://github.com/tempoxyz/pympp) - Python · `pympp` · official
- [mpp-go](https://github.com/tempoxyz/mpp-go) - Go · `github.com/tempoxyz/mpp-go` · official
- [mpp-rs](https://github.com/tempoxyz/mpp-rs) - Rust · `mpp` · official
- [mpp-rb](https://github.com/stripe/mpp-rb) - Ruby · `mpp-rb` · official

**Poppy**

- [Official Company Kit](https://github.com/personal-agent-protocol/personal-agent-protocol) -  · `kit/company im Repository` · official
- [Datalayer Personal Agent Protocol](https://github.com/datalayer/personal-agent-protocol) - Python, TypeScript · `personal-agent-protocol; @datalayer/personal-agent-protocol`

**PACT**

- [PACT TypeScript packages](https://github.com/openpactprotocol/openpactprotocol) - TypeScript · `@openpactprotocol/protocol; @openpactprotocol/client` · official

**MCP**

- [MCP TypeScript v2](https://github.com/modelcontextprotocol/typescript-sdk) - TypeScript, JavaScript · `@modelcontextprotocol/server; @modelcontextprotocol/client` · official
- [MCP Python](https://github.com/modelcontextprotocol/python-sdk) - Python · `mcp` · official
- [MCP PHP](https://github.com/modelcontextprotocol/php-sdk) - PHP · `mcp/sdk` · official
- [MCP Rust](https://github.com/modelcontextprotocol/rust-sdk) - Rust · `rmcp` · official
- [MCP Go](https://github.com/modelcontextprotocol/go-sdk) - Go · `github.com/modelcontextprotocol/go-sdk/mcp` · official
- [MCP .NET](https://github.com/modelcontextprotocol/csharp-sdk) - .NET · `ModelContextProtocol` · official
- [MCP Java](https://github.com/modelcontextprotocol/java-sdk) - Java · `io.modelcontextprotocol.sdk:mcp` · official

**A2A**

- [A2A JavaScript](https://github.com/a2aproject/a2a-js) - TypeScript, JavaScript · `@a2a-js/sdk` · official
- [A2A Python](https://github.com/a2aproject/a2a-python) - Python · `a2a-sdk` · official
- [A2A Rust](https://github.com/a2aproject/a2a-rs) - Rust · `a2a-lf; a2a-client-lf; a2a-server-lf` · official
- [A2A Go](https://github.com/a2aproject/a2a-go) - Go · `github.com/a2aproject/a2a-go/v2` · official
- [A2A .NET](https://github.com/a2aproject/a2a-dotnet) - .NET · `A2A` · official
- [A2A Java](https://github.com/a2aproject/a2a-java) - Java · `org.a2aproject.sdk:a2a-java-sdk-reference-jsonrpc` · official

**AXP**

- [AXP schemas and services](https://github.com/agentic-commerce-lab/AXP-protocol) -  · official

**MCP Apps**

- [MCP Apps SDK](https://github.com/modelcontextprotocol/ext-apps) - TypeScript · `@modelcontextprotocol/ext-apps` · official

**L402**

- [L402 JavaScript SDKs](https://github.com/lightninglabs/L402sdk) - TypeScript, JavaScript · `@lightninglabs/l402; @lightninglabs/l402-ai` · official
- [L402 Rust core and language bindings](https://github.com/lightninglabs/L402sdk) - Rust, Go, Python · official

**ATXP**

- [ATXP SDK](https://github.com/atxp-dev/sdk) - TypeScript, JavaScript · `@atxp/client; @atxp/server; @atxp/express; @atxp/x402` · official

## Reference implementations and test suites

Samples, validators and conformance tests published by the protocol projects themselves. Independent test suites are marked as such.

- [UCP samples](https://github.com/Universal-Commerce-Protocol/samples) - Official sample implementations for the Universal Commerce Protocol.
- [UCP conformance tests](https://github.com/Universal-Commerce-Protocol/conformance) - Test suite to check a UCP implementation against the specification.
- [UCP schema validator](https://github.com/Universal-Commerce-Protocol/ucp-schema) - Validates UCP documents against the published schemas.
- [AP2](https://github.com/google-agentic-commerce/AP2) - Agent Payments Protocol specification, reference code and samples for mandates.
- [A2A x402 extension](https://github.com/google-agentic-commerce/a2a-x402) - Adds x402 crypto payments to agent-to-agent conversations.
- [x402](https://github.com/x402-foundation/x402) - HTTP-native payments: specification and reference packages from the x402 Foundation.
- [x402 Conformance (independent)](https://github.com/atsp-protocol/x402-conformance) - Open source test suite by Optitransfer for x402 servers, clients and facilitators, including payments that fail, time out or arrive twice. Not published by the x402 Foundation.
- [Visa Trusted Agent Protocol sample](https://github.com/visa/trusted-agent-protocol) - Sample merchant and agent flow for signed, identifiable shopping agents.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) - Reference servers that show how tools and data are exposed through MCP.
- [A2A samples](https://github.com/a2aproject/a2a-samples) - Sample agents and clients for the Agent2Agent protocol.
- [A2A CLI](https://github.com/a2aproject/a2a-cli) - Official command line client for testing A2A-compatible agents.

## Payments for agents

Developer resources from networks and payment providers for purchases that an agent initiates. A comparison is in the [payment providers guide](https://www.agentic-commerce.sh/en/guides/payment-providers-for-agent-purchases/).

- [Visa Intelligent Commerce](https://developer.visa.com/docs/visa-intelligent-commerce) - Visa's developer programme for agent-initiated card payments. [Analysis](https://www.agentic-commerce.sh/en/news/visa-agentic-ready-program/)
- [Mastercard Agent Pay with Ant International](https://www.ant-intl.com/en/news/detail/mastercard-and-ant-international-advance-trusted-agentic-commerce-in-asia-pacific/) - Agent payments tested with Antom in Asia Pacific. [Analysis](https://www.agentic-commerce.sh/en/news/mastercard-antom-agent-pay-singapore/)
- [Stripe agentic commerce docs](https://docs.stripe.com/agentic-commerce) - Stripe's documentation for selling through AI agents.
- [Stripe referral fees for agents](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens/referral-fees) - Private preview: whoever issues a shared payment token can set a fee of up to 50% per sale, paid by the seller or its platform. [Analysis](https://www.agentic-commerce.sh/en/news/stripe-shared-payment-tokens-agent-referral-fees/)
- [Adyen agentic commerce docs](https://docs.adyen.com/online-payments/agentic-commerce) - Adyen's documentation for payments initiated by AI agents. [Analysis](https://www.agentic-commerce.sh/en/news/adyen-agentic-klarna-checkout/)
- [PayPal Agentic Commerce Services](https://developer.paypal.com/agentic-commerce-services/about) - PayPal's developer services for agentic commerce. [Analysis](https://www.agentic-commerce.sh/en/news/paypal-agentic-virtual-card/)
- [Lightspark Agent Accounts](https://www.lightspark.com/news/lightspark/introducing-lightspark-agent-accounts) - Payment accounts that an AI agent can hold and spend from. [Analysis](https://www.agentic-commerce.sh/en/news/lightspark-agent-accounts/)
- [AWS Marketplace agentic payments](https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/) - Pay-per-request purchases by agents with x402 and AgentCore. [Analysis](https://www.agentic-commerce.sh/en/news/aws-marketplace-agentcore-x402/)
- [AWS AgentCore payments](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/) - Checkout for a merchant's own shopping agent through Stripe, PayPal or Amazon Pay. The buyer approves items and total. [Analysis](https://www.agentic-commerce.sh/en/news/aws-agentcore-payments-merchant-agent-checkout/)

## Agent identity and verification

How a merchant recognises a legitimate shopping agent. Background in the [Web Bot Auth guide](https://www.agentic-commerce.sh/en/guides/tell-shopping-agents-from-bots/).

- [IETF Web Bot Auth working group](https://datatracker.ietf.org/wg/webbotauth/about/) - Standardises how bots and agents authenticate to websites.
- [RFC 9421 · HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421) - The signature mechanism that Web Bot Auth builds on.
- [Cloudflare verified bots and agents](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/) - How Cloudflare verifies bots and agents at the network edge. Signed agents have been part of this category since July 2026.
- [Cloudflare · Securing agentic commerce](https://blog.cloudflare.com/secure-agentic-commerce) - Agent verification together with Visa and Mastercard.
- [OpenAI · Cloud browser access](https://developers.openai.com/commerce/agent-access) - How a site recognises ChatGPT's cloud browser by its request signatures and lets it through bot protection. [Analysis](https://www.agentic-commerce.sh/en/news/openai-chatgpt-agent-access-bot-blocking-allowlist/)
- [Merchant Verification File (MVF)](https://github.com/fidemcheck/mvf-spec) - Draft from Fidem: a signed file at /.well-known/ names the registered company behind a shop domain, so an agent can check the merchant before paying.
- [Openbuy](https://github.com/borjasolerme/Openbuy) - Open-source merchant SDK (MIT, TypeScript) that verifies the agent (Web Bot Auth, Visa Trusted Agent Protocol, Mastercard Agent Pay, UCP signatures), applies the merchant's limits and AP2 mandates, asks the buyer when needed and signs a receipt for each payment.

## Shopping agents and assistants

Consumer and business agents that search, compare and buy. Each entry links the announcement and an analysis for merchants.

- [ChatGPT Wallet](https://openai.com/index/introducing-chatgpt-wallet/) - OpenAI connects the conversation to payment and checkout. [Analysis](https://www.agentic-commerce.sh/en/news/chatgpt-wallet-agent-payments/)
- [ChatGPT Business Hub](https://openai.com/index/introducing-businesses-chatgpt/) - Business agents inside ChatGPT. [Analysis](https://www.agentic-commerce.sh/en/news/chatgpt-business-agents-outside-us/)
- [OpenAI dots](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) - Personal agents with their own cloud browser, in ChatGPT Plus and in Europe since December 2026. Wallet payments are limited to the US. [Analysis](https://www.agentic-commerce.sh/en/news/openai-dots-chatgpt-plus-europe/)
- [Gemini Tasks with Google Pay](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) - Gemini can complete purchases with Google Pay in the US. [Analysis](https://www.agentic-commerce.sh/en/news/gemini-tasks-google-pay-shopping/)
- [Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) - In the US it watches a product for a deal and checks out with Google Pay once the shopper confirms. [Analysis](https://www.agentic-commerce.sh/en/news/google-gemini-agent-google-pay-checkout-ucp/)
- [Google Wallet in AI Mode](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/) - Spending context from Google Wallet in AI Mode in Search. [Analysis](https://www.agentic-commerce.sh/en/news/google-wallet-personal-intelligence/)
- [Alexa for Shopping](https://www.aboutamazon.com/news/retail/alexa-for-shopping-text-to-shop) - Shopping by text message with Alexa. [Analysis](https://www.agentic-commerce.sh/en/news/alexa-text/)
- [Meta Muse](https://about.fb.com/news/2026/12/muse-is-now-in-india-and-connects-people-with-the-brands-they-love-and-use-daily/) - Meta's personal agent, in the EU since December 7 and in India since December 15, 2026. It asks for approval before a purchase. [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-india-launch-shop-by-razorpay/)
- [Poppy by Sierra](https://sierra.ai/uk/blog/releasing-poppy) - Personal agents that work with businesses through the Personal Agent Protocol. [Analysis](https://www.agentic-commerce.sh/en/news/poppy-personal-agent-protocol-1-0/)
- [Instinct with Alexa for Shopping](https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping) - The AI assistant Instinct shows Amazon recommendations in iMessage and RCS in the US. The checkout stays at Amazon. [Analysis](https://www.agentic-commerce.sh/en/news/amazon-instinct-alexa-for-shopping-ai-assistant/)
- [Twin](https://www.checkout.com/newsroom/checkout-com-and-twin-partner-to-power-agentic-commerce-in-europe) - French AI assistant on WhatsApp. Checkout.com issues a single-use credential for each approved purchase. [Analysis](https://www.agentic-commerce.sh/en/news/checkout-com-twin-whatsapp-ai-shopping-assistant-payments/)
- [Naver Bird](https://www.navercorp.com/media/pressReleasesDetail?seq=10035002) - Compares prices, shops and books across Naver's services in South Korea. Payment needs the user's approval. [Analysis](https://www.agentic-commerce.sh/en/news/naver-bird-ai-agent-shopping-korea/)
- [Klarna AI assistant](https://investors.klarna.com/News--Events/news/news-details/2026/From-returns-to-restaurant-bookings-Klarnas-AI-assistant-finds-the-best-product--price-buys-it-for-you-and-you-dont-pay-until-it-arrives-2026-AsJ__j3bx3/default.aspx) - An assistant that finds, buys and pays in WhatsApp and iMessage. [Analysis](https://www.agentic-commerce.sh/en/news/klarna-ai-assistant-whatsapp-imessage/)
- [mate](https://www.einnews.com/pr_news/955148658/mate-launches-text-based-ai-shopping-agent-ahead-of-black-friday) - A shopping agent inside the messaging thread. [Analysis](https://www.agentic-commerce.sh/en/news/mate-shopping-agent-chat/)
- [Squaremates](https://squareup.com/us/en/press/introducing-squaremates) - Square's agent for work across a seller's business. [Analysis](https://www.agentic-commerce.sh/en/news/square-squaremates-seller-agent/)
- [opencommerce](https://opencommerce.sh) - Agentcard's shopping tool for an existing assistant over MCP, with a passkey approval for every purchase.

## Open source experiments

Experimental prototypes and tools from the [Shopware Agentic Commerce Lab](https://github.com/agentic-commerce-lab), open source under their own licences.

- [Agentic Resource Discovery](https://github.com/agentic-commerce-lab/agentic-resource-discovery-plugin) - Help an agent understand what a shop offers and how to work with it. The plugin publishes a directory of data, services and available actions.
- [Agentic Experience Protocol](https://github.com/agentic-commerce-lab/AXP-protocol) - A product is more than a name and a price. AXP brings variants, configurations, quality signals and embedded experiences into an agent’s interface.
- [WebMCP for Shopware](https://github.com/agentic-commerce-lab/webmcp-plugin) - Search products, select variants and work with the cart: the shop exposes these capabilities inside the current browser session.
- [Bright Shelf](https://getbrightshelf.com/) - Drafts product imagery, ads and short videos. The shop URL provides context about the brand and its tone.
- [Commerce Client SDK](https://github.com/agentic-commerce-lab/commerce-client-sdk/releases/tag/v0.1.0) - REST clients in TypeScript and Python for UCP discovery, carts and checkout.
- [Shopping Assistant Starter Kit](https://github.com/agentic-commerce-lab/shopping-assistant-starter-kit) - A shopping assistant in the merchant’s own shop: customers can ask questions, compare products and add suitable items to their cart.
- [Sales Agent Harness](https://github.com/agentic-commerce-lab/sales-agent-harness) - A sales agent needs reliable rules. This framework connects advice, product search and cart preparation to the merchant’s policies and systems.
- [Shopware as an MCP App](https://github.com/agentic-commerce-lab/swag-mcp-app) - Bring the catalogue into the assistant: customers search for items, see product cards and prepare their cart in a conversation.
- [A2UI for Shopware Frontends](https://github.com/agentic-commerce-lab/SwagA2UI) - What does a shop look like when its interface responds to the customer’s current intention? This experiment lets an agent generate relevant views and render them in the browser.
- [Page Agent Bridge](https://github.com/agentic-commerce-lab/PageAgentShopwareBridge) - A customer describes what they want to do. An agent panel can read the shop page and carry out steps through its interface.
- [Merchant Quote Agent](https://github.com/agentic-commerce-lab/merchant-quote-agent-plugin) - A B2B customer asks for a better price. The Quote Agent responds within the discount limits set by the merchant.
- [Shopware × Claude Commerce](https://github.com/agentic-commerce-lab/shopware-claude-commerce) - Two perspectives on the same business: a shopping agent finds products and prepares a purchase. A merchant agent reviews sales and proposes changes.
- [x402 Payments](https://github.com/agentic-commerce-lab/x402-payment-plugin) - How does an automated buyer pay? This project explores a payment flow in which the shop sends a payment request and the buyer signs it digitally.
- [Pawl](https://github.com/agentic-commerce-lab/pawl) - Agents can write a great deal of code. Pawl connects requirements to verifiable outcomes and records which work actually passes a check.
- [Agent in a Box](https://github.com/agentic-commerce-lab/agent-in-a-box) - A workspace for the coding agent: tools and runtime live in a development environment dedicated to the project.
- [RFQ Bench](https://github.com/agentic-commerce-lab/rfq-bench) - Which agent negotiates better, and at what cost? RFQ Bench compares buyers, sellers and strategies in controlled B2B negotiations.
- [Lightcone](https://github.com/agentic-commerce-lab/lightcone-webmcp-game) - A game of hide-and-seek with an agent that sees very little of its surroundings. It needs to use tools and adapt its search during play.

## Research, benchmarks and data

A selection of studies and measurements with a public source. The [study directory](https://www.agentic-commerce.sh/en/studies/) lists more of them with method and charts, and [agentic commerce statistics](https://www.agentic-commerce.sh/en/guides/agentic-commerce-statistics/) has dated figures.

- [AI Bestseller List](https://www.agentic-commerce.sh/en/ai-bestseller-list/) - Which retailers ChatGPT, Gemini, Google AI Mode and Perplexity name for 500 purchase questions in Germany and the US, by industry. Repeated monthly.
- [Visa AI shopping benchmark](https://visa.gcs-web.com/news-releases/news-release-details/visa-releases-first-its-kind-industry-benchmark-ai-shopping) - 22 models tested across 15 shopping scenarios. [Analysis](https://www.agentic-commerce.sh/en/news/visa-benchmark/)
- [a16z · Welcome to the B2A economy](https://a16z.com/welcome-to-the-b2a-economy-how-agents-buy/) - How shopping agents choose what to buy and where. [Analysis](https://www.agentic-commerce.sh/en/news/a16z-test-shopping-agents-choose-sellers/)
- [MARK · AI models and shopping agents compared](https://marksuite.ai/insights/ai-recommends-your-brand-can-it-sell-your-products) - The same shopping questions to three AI models and two agents, daily over Black Friday 2026: they pick different retailers. [Analysis](https://www.agentic-commerce.sh/en/news/mark-study-ai-models-shopping-agents-pick-different-retailers/)
- [What Is Your AI Agent Buying?](https://arxiv.org/abs/2508.02630) - Paper that tests how position, price, ratings and labels change what an AI agent buys.
- [Magentic Marketplace](https://arxiv.org/abs/2510.25779) - Open source environment from Microsoft Research for studying markets in which buyer and seller agents trade.
- [Microsoft Clarity · Agent sessions over Black Friday](https://clarity.microsoft.com/blog/ai-agents-black-friday-cyber-monday) - Agent traffic in 979 commerce projects: about 1 in 500 sessions included a purchase. [Analysis](https://www.agentic-commerce.sh/en/news/microsoft-clarity-ai-agent-sessions-purchase-rates/)
- [Cloudflare Radar · Personal agents over Black Friday](https://radar.cloudflare.com/bfcm/2026) - How often personal agents browse shops and how rarely they reach cart or payment. [Analysis](https://www.agentic-commerce.sh/en/news/cloudflare-radar-ai-shopping-agents-black-friday/)
- [BrightEdge · Amazon and Walmart in AI search](https://www.brightedge.com/resources/research-reports/amazon-walmart-ai-search) - Which retailers ChatGPT and Google AI Overviews cite, Cyber Monday week 2025 against 2026. [Analysis](https://www.agentic-commerce.sh/en/news/brightedge-amazon-chatgpt-citations-walmart/)
- [The Payments Association · State of Agentic Commerce 2026](https://paymentsintelligence.foleon.com/payments-intelligence/state-of-agentic-commerce-report-2026/) - UK trade body on delegated purchases and liability, with a survey of 100 decision-makers at UK online retailers. [Analysis](https://www.agentic-commerce.sh/en/news/payments-association-state-of-agentic-commerce-2026-report/)
- [Bundeskartellamt · Agentic AI and competition](https://www.bundeskartellamt.de/SharedDocs/Meldung/DE/Pressemitteilungen/2026/12_07_2026_KI-Agentenpapier.html) - Working paper by Germany's competition authority on shopping agents, self-preferencing and blocked agents. In German. [Analysis](https://www.agentic-commerce.sh/en/news/bundeskartellamt-ai-agents-competition-working-paper/)
- [McKinsey · Who wins when AI does the shopping?](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/who-wins-when-ai-does-the-shopping-new-evidence-on-agentic-commerce) - New evidence on how agents shift purchasing.
- [G2 · Merchant readiness for agentic commerce](https://research-hub.g2.com/merchant-readiness-for-agentic-commerce) - Can merchants identify agent orders? [Analysis](https://www.agentic-commerce.sh/en/news/g2-study-identify-ai-agent-orders/)
- [i22 · Agentic commerce readiness study](https://i22.ai/agentic-commerce-readiness-studie) - How far an AI agent gets in 48 German online shops. [Analysis](https://www.agentic-commerce.sh/en/news/i22-study-shopping-agents-german-shops/)
- [Forter · AI agent order data](https://www.forter.com/blog/ai-agent-order-data/) - What early agent orders show about checkout and fraud. [Analysis](https://www.agentic-commerce.sh/en/news/forter-orders/)
- [DHL eCommerce · AI price comparison survey](https://group.dhl.com/en/media-relations/press-releases/2026/nearly-nine-in-ten-shoppers-use-or-plan-to-use-ai-to-find-the-best-price.html) - Nearly nine in ten shoppers use or plan to use AI to find the best price. [Analysis](https://www.agentic-commerce.sh/en/news/black-friday-2026-ai-price-comparison/)
- [Gartner · CMOs and brand information in AI](https://www.gartner.com/en/newsroom/press-releases/2026-11-09-gartner-survey-finds-42-percent-of-cmos-are-monitoring-brand-misinformation-in-ai-generated-content) - How marketing teams monitor what AI says about their brand. [Analysis](https://www.agentic-commerce.sh/en/news/gartner-ai-brand-information/)
- [Finray · AgentRadar](https://finray.tech/agent-radar/) - Map of payment and finance MCP servers by category, with dated weekly npm and PyPI downloads and public source data.

## Tools for merchants

Vendor-neutral checks a merchant can run before talking to providers.

- [Agentic Commerce Readiness Scanner](https://scanner.agentic-commerce.org/) - 32 public checks in 8 categories: what agents can read on a shop's website.
- [acr-scanner](https://github.com/aithos-ecommerce/acr-scanner) - Open source command line tool and GitHub Action by Aithos: 25 checks of a store's public pages against a published scoring grid. Aithos also sells services to merchants.
- [UCP conformance tests](https://github.com/Universal-Commerce-Protocol/conformance) - Check a UCP endpoint against the specification.
- [Purchase acceptance test](https://www.agentic-commerce.sh/en/guides/testing-agent-purchases/) - Test scenarios for agent purchases, from approval to order.
- [Tallygator · robots.txt checker for AI shopping agents](https://tallygator.com/tools/robots-txt-checker) - Shows which shopping agents and AI training crawlers a store's robots.txt lets in.

## Standards bodies and communities

Where the open standards behind agentic commerce are developed.

- [Agentic Commerce Alliance](https://www.agentic-commerce.org/) - Independent, non-profit alliance of merchants, platforms, payment providers and integrators.
- [NRF Trusted Agentic Commerce Initiative](https://nrf.com/media-center/press-releases/nrf-launches-trusted-agentic-commerce-initiative-to-promote-responsible-innovation) - US retailers on liability, fraud, payments and security for shopping agents, with PwC. Announced in December 2026. [Analysis](https://www.agentic-commerce.sh/en/news/nrf-trusted-agentic-commerce-initiative-pwc-retailers/)
- [Agentic Commerce Commons](https://agenticcommercecommons.org/) - Nonprofit for open standards between buyer and seller agents, in formation. First standards are announced for January 2027. [Analysis](https://www.agentic-commerce.sh/en/news/agentic-commerce-commons-buyer-seller-agents-standard/)
- [Agentic AI Foundation](https://aaif.io/) - Linux Foundation home for open agent standards, including MCP.
- [W3C Web Machine Learning Community Group](https://www.w3.org/community/webmachinelearning/) - Incubates WebMCP, structured tools for agents in the browser.
- [IETF Web Bot Auth](https://datatracker.ietf.org/wg/webbotauth/about/) - Working group for agent and bot authentication.
- [x402 Foundation](https://github.com/x402-foundation) - Governance and working groups for x402, including identity and card acceptance.
- [FIDO Alliance](https://fidoalliance.org/) - Standardisation work to which AP2 has been contributed.

## Recent developments

Announcements from the last weeks, each with the original source and a short analysis for merchants.

- **2026-12-30** · [South Korea plans AI agent payments with two agents: one finds the product, the bank’s own agent pays](https://www.fsc.go.kr/eng/pr010101/88498) · [Analysis](https://www.agentic-commerce.sh/en/news/south-korea-k-agent-ai-agent-payments-banks/)
- **2026-12-30** · [Target says its AI traffic grew more than 800% in a year. One number is missing](https://corporate.target.com/news-features/article/2026/12/target-technology-innovation) · [Analysis](https://www.agentic-commerce.sh/en/news/target-ai-traffic-800-percent-ask-target/)
- **2026-12-29** · [FCA survey: only 18% of UK adults are comfortable letting an AI agent buy, even with their approval](https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf) · [Analysis](https://www.agentic-commerce.sh/en/news/fca-ai-agents-survey-uk-shoppers-approval/)
- **2026-12-29** · [ABB Bank’s AI assistant now sells electronics: customers in Azerbaijan search and pay with Mastercard Agent Pay in their banking app](https://abb-bank.az/en/xeberler/abb-ve-mastercard-regionda-ilk-agent-esasli-alis-veris-ve-odenis-xidmetini-teqdim-edir) · [Analysis](https://www.agentic-commerce.sh/en/news/abb-bank-mastercard-agent-pay-ai-shopping/)
- **2026-12-25** · [Who pays when an AI agent orders the wrong thing? In Japan, a proposal starts with the AI provider, and shops can owe a share](https://docs.jpai.or.jp/Personal_AI_Agenda_2026_JPAIF.pdf) · [Analysis](https://www.agentic-commerce.sh/en/news/jpaif-japan-ai-agent-wrong-order-liability/)
- **2026-12-24** · [India asks who is responsible when an AI agent goes too far: what the consultation means for merchants](https://innovateindia.mygov.in/ai-consultation/) · [Analysis](https://www.agentic-commerce.sh/en/news/india-ai-agent-liability-consultation-payments/)
- **2026-12-24** · [PYMNTS and PayPal: 31% would send their AI shopping agent to another store if their pay later option is missing](https://www.pymnts.com/consumer-insights/2026/121-million-consumers-would-tell-ai-shopping-agents-to-switch-stores-or-skip-a-purchase-over-bnpl/) · [Analysis](https://www.agentic-commerce.sh/en/news/pymnts-paypal-bnpl-ai-shopping-agents-survey/)
- **2026-12-23** · [Prava lets AI agents check out at more than 15,000 merchants, and the shop doesn’t have to do a thing](https://www.prava.space/blog/prava-commerce-api) · [Analysis](https://www.agentic-commerce.sh/en/news/prava-commerce-api-ai-agent-checkout-merchants/)
- **2026-12-23** · [eBay study: a small AI out-negotiates GPT-5.6 because it knows when to say yes](https://arxiv.org/abs/2612.31168) · [Analysis](https://www.agentic-commerce.sh/en/news/ebay-best-offer-ai-agents-negotiation-study/)
- **2026-12-23** · [BBVA bars customers from giving bank passwords to AI agents: what that means for your checkout](https://www.eldebate.com/economia/20261226/bbva-incluye-clausula-contratos-blindarse-frente-mal-ia-clientes_495495.html) · [Analysis](https://www.agentic-commerce.sh/en/news/bbva-ai-agents-banking-passwords-clause/)
- **2026-12-23** · [OpenAI explains how ChatGPT search ranks results: three factors for web pages, a different list for merchants](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization) · [Analysis](https://www.agentic-commerce.sh/en/news/chatgpt-search-ranking-factors-relevance-recency-intent/)
- **2026-12-22** · [Ask an AI where it’s cheapest and you may get last year’s price: what a small test in Japan found](https://www.afpbb.com/articles/-/3668560) · [Analysis](https://www.agentic-commerce.sh/en/news/ai-assistants-outdated-prices-reiclam-iphone-17-test/)
- **2026-12-22** · [Mercari lets Meta’s Muse sell for its users: the AI agent can list items and move prices by up to 20%](https://about.mercari.com/press/news/articles/20261222_muse/) · [Analysis](https://www.agentic-commerce.sh/en/news/mercari-meta-muse-ai-agent-sells-listings/)
- **2026-12-22** · [OneBank AI Card: what AI agents bought in the first two weeks, and five places where their payments get stuck](https://smartbank.co.jp/news/agenticcommerce_partner/) · [Analysis](https://www.agentic-commerce.sh/en/news/onebank-ai-card-ai-agent-payments-declined/)
- **2026-12-22** · [UCP adds product condition: new, used or refurbished, and what happens to products that say nothing](https://github.com/Universal-Commerce-Protocol/ucp/pull/1070) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-product-condition-new-used-refurbished/)
- **2026-12-22** · [Checkout.com pays for Twin’s WhatsApp shopping assistant: what reaches the shop when an AI agent buys](https://www.checkout.com/newsroom/checkout-com-and-twin-partner-to-power-agentic-commerce-in-europe) · [Analysis](https://www.agentic-commerce.sh/en/news/checkout-com-twin-whatsapp-ai-shopping-assistant-payments/)
- **2026-12-21** · [UnionPay opens its AI agent payments to merchants: every agent gets an ID, and every purchase needs a yes](https://www.news.cn/money/20261221/49103f02ebbf419a89a3072dd891b3ac/c.html) · [Analysis](https://www.agentic-commerce.sh/en/news/unionpay-apop-ai-agent-payments/)
- **2026-12-21** · [Stripe now shows merchants which AI agents bought from them, and leaves out the sales an agent only recommended](https://x.com/stripe/status/2135079149178138632) · [Analysis](https://www.agentic-commerce.sh/en/news/stripe-dashboard-agentic-transactions-filter/)
- **2026-12-21** · [Shopware’s MCP gets a state transition tool: an AI assistant can cancel, refund and ship, after a dry run](https://github.com/shopware/shopware/pull/23712) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-mcp-state-transition-tool-refunds-dry-run/)
- **2026-12-21** · [Shopware’s MCP endpoints go stateless by default, and Claude Code needs its toolsets in the URL](https://github.com/shopware/shopware/pull/23706) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-mcp-stateless-default-toolsets-claude-code/)
- **2026-12-21** · [Amazon lets the AI assistant Instinct recommend its products through Alexa for Shopping and keeps the checkout](https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping) · [Analysis](https://www.agentic-commerce.sh/en/news/amazon-instinct-alexa-for-shopping-ai-assistant/)
- **2026-12-21** · [Shopware Agentic Commerce now serves UCP for headless sales channels without a domain](https://github.com/shopware/agentic-commerce/pull/477) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-ucp-headless-sales-channel-without-domain/)
- **2026-12-20** · [ChatGPT and Gemini send shoppers to fake shops: what three studies found and what brands can do](https://www.sankei.com/article/20261220-X4XDY25EIBMI3NB7NVRQV7PFDM/) · [Analysis](https://www.agentic-commerce.sh/en/news/chatgpt-gemini-fake-shops-trend-micro-podqi/)
- **2026-12-20** · [Meta’s WhatsApp block on rival AI agents: the UK orders access, Israel wins an injunction](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-whatsapp-ai-agent-block-cma-israel-instinct/)
- **2026-12-19** · [Adyen survey: 46% in Germany would let AI buy without asking, but only 21% trust it with the detergent](https://www.adyen.com/press-and-media/adyen-research-young-shoppers-trust-ai-to-shop-on-behalf) · [Analysis](https://www.agentic-commerce.sh/en/news/adyen-survey-ai-shopping-without-approval/)
- **2026-12-19** · [Shopware’s new MCP sync tool lets an AI assistant change hundreds of records and show a dry run first](https://github.com/shopware/shopware/pull/22037) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-mcp-sync-tool-bulk-changes-dry-run/)
- **2026-12-18** · [Meta’s Muse will pass your shopping interests to Facebook and Instagram, and ads may use them from March 31](https://muse.ai/blog/muse-interests-connector) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-interests-connector-facebook-instagram-ads/)
- **2026-12-18** · [Fender told AI shopping agents, in the customer's voice, to buy only from Fender](https://www.engadget.com/2351172/fender-changes-its-online-stores-instructions-for-ai-shopping-assistants-after-accusations-of-prompt-injection/) · [Analysis](https://www.agentic-commerce.sh/en/news/fender-agents-md-ai-shopping-agent-instructions/)
- **2026-12-18** · [Stripe referral fees: AI shopping agents can bill merchants up to 50% per sale](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens/referral-fees) · [Analysis](https://www.agentic-commerce.sh/en/news/stripe-shared-payment-tokens-agent-referral-fees/)
- **2026-12-18** · [Shopware Agentic Commerce 1.6.0: product feeds now rebuild every day](https://github.com/shopware/agentic-commerce/releases/tag/1.6.0) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-agentic-commerce-1-6-0-daily-product-feeds/)
- **2026-12-17** · [Kakao Kanana Business Connect: KakaoTalk agents order and pay through UCP](https://business.kakao.com/kananabusinessconnect) · [Analysis](https://www.agentic-commerce.sh/en/news/kakao-kanana-business-connect-ucp-kakaotalk-checkout/)
- **2026-12-17** · [Shopware and A2CN put two AI agents at the negotiating table](https://a2cn.io/case-studies/shopware) · [Analysis](https://www.agentic-commerce.sh/en/news/a2cn-shopware-ai-agents-negotiate/)
- **2026-12-17** · [UCP pins shopping links to a release and makes room for WebMCP](https://github.com/Universal-Commerce-Protocol/ucp/pull/793) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-shopping-permalink-version-webmcp/)
- **2026-12-16** · [Google’s and Meta’s AI agents are phoning businesses: what 29 million calls show and how to answer](https://www.invoca.com/reports/the-rise-of-personal-ai-agent-calls) · [Analysis](https://www.agentic-commerce.sh/en/news/google-ask-for-me-meta-muse-ai-agents-calling-businesses/)
- **2026-12-16** · [OpenAI says top sites block ChatGPT agents half as often. Here’s how a shop lets the agent in](https://developers.openai.com/commerce/agent-access) · [Analysis](https://www.agentic-commerce.sh/en/news/openai-chatgpt-agent-access-bot-blocking-allowlist/)
- **2026-12-16** · [Mirakl survey: 72% of recent AI shoppers hit a problem, mostly out-of-stock items or stale prices](https://www.mirakl.com/news/holiday-season-2026-half-online-shoppers-used-ai-but-three-in-four-ai-shoppers-hit-problem/) · [Analysis](https://www.agentic-commerce.sh/en/news/mirakl-harris-poll-ai-shopping-stock-price-problems/)
- **2026-12-16** · [BrightEdge: ChatGPT has almost stopped linking to Amazon, while Walmart holds a quarter of citations](https://www.brightedge.com/resources/research-reports/amazon-walmart-ai-search) · [Analysis](https://www.agentic-commerce.sh/en/news/brightedge-amazon-chatgpt-citations-walmart/)
- **2026-12-16** · [Phia: visits from Claude and Gemini show up almost entirely as “direct” in web analytics](https://www.prnewswire.com/news-releases/phia-launches-phia-intelligence-debuting-with-a-report-on-how-ai-assistants-drove-holiday-shopping-302968612.html) · [Analysis](https://www.agentic-commerce.sh/en/news/phia-dark-ai-shopping-traffic-claude-gemini/)
- **2026-12-16** · [Naver launches Bird, an AI agent that shops and books across its Korean services](https://www.navercorp.com/media/pressReleasesDetail?seq=10035002) · [Analysis](https://www.agentic-commerce.sh/en/news/naver-bird-ai-agent-shopping-korea/)
- **2026-12-16** · [Sign in with Claude: users can now create accounts straight from the chat](https://claude.com/resources/articles/connect-plugins-with-claude-account) · [Analysis](https://www.agentic-commerce.sh/en/news/sign-in-with-claude-plugins-merchants/)
- **2026-12-15** · [Parloa survey: 22% of US shoppers trust an AI assistant most, only 10% the retailer’s own website](https://www.parloa.com/blog/ai-powered-consumer-holiday-shopping/) · [Analysis](https://www.agentic-commerce.sh/en/news/parloa-survey-shoppers-trust-ai-assistants-retailers/)
- **2026-12-15** · [Drei and LAMIE insure AI shopping agent mistakes in Austria](https://www.drei.at/media/common/info/online-shopping-schutz/ipid-drei-online-shopping-schutz-pro.pdf) · [Analysis](https://www.agentic-commerce.sh/en/news/drei-lamie-ai-shopping-agent-insurance-austria/)
- **2026-12-15** · [Meta Muse launches in India with 17 services, and Razorpay plans to plug in 5,000+ brands at once](https://about.fb.com/news/2026/12/muse-is-now-in-india-and-connects-people-with-the-brands-they-love-and-use-daily/) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-india-launch-shop-by-razorpay/)
- **2026-12-15** · [Google Cloud shows Gemini shopping agents on 12 retailer sites, from Macy’s to Allegro](https://www.prnewswire.com/news-releases/12-days-of-agentic-shopping-how-global-retailers-use-google-clouds-gemini-for-customer-experience-to-reinvent-the-holiday-customer-journey-302967382.html) · [Analysis](https://www.agentic-commerce.sh/en/news/google-cloud-gemini-shopping-agent-retailers/)
- **2026-12-14** · [John Lewis puts its own gift adviser inside ChatGPT. The ad turns into a conversation](https://www.johnlewispartnership.co.uk/media-centre/latest-news/2026/23991) · [Analysis](https://www.agentic-commerce.sh/en/news/john-lewis-chatgpt-sponsored-agent-gift-adviser/)
- **2026-12-14** · [Google’s new Gemini agent waits for the deal, then checks out with Google Pay](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) · [Analysis](https://www.agentic-commerce.sh/en/news/google-gemini-agent-google-pay-checkout-ucp/)
- **2026-12-14** · [UCP PHP SDK 1.0.0-rc1: Shopware’s Agentic Commerce branch now runs on the first release candidate](https://github.com/shopware/agentic-commerce/pull/486) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-ucp-php-sdk-1-0-0-rc1-release-candidate/)
- **2026-12-13** · [UCP defines bundles: how a shopping agent reads a kit in the cart without counting it twice](https://github.com/Universal-Commerce-Protocol/ucp/pull/976) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-bundles-nested-line-items-parent-id/)
- **2026-12-13** · [UCP now requires HTTPS for product images, links and checkout addresses](https://github.com/Universal-Commerce-Protocol/ucp/pull/1176) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-https-required-product-images-links-checkout/)
- **2026-12-11** · [Amex Offers in ChatGPT: the card offer now shows up in the conversation](https://www.americanexpress.com/en-us/newsroom/technology-innovation/amex-offers-chatgpt-integration/) · [Analysis](https://www.agentic-commerce.sh/en/news/amex-offers-chatgpt-plugin-merchant-offers/)
- **2026-12-11** · [Bain: nearly half of AI shoppers use it to hunt for deals, and agents only recommend prices they can see](https://www.prnewswire.com/news-releases/85-billion-in-black-friday-cyber-monday-sales-show-that-value-seeking-has-gone-mainstream-this-holiday-seasonbain--company-302964808.html) · [Analysis](https://www.agentic-commerce.sh/en/news/bain-holiday-report-ai-price-comparison-all-in-price/)
- **2026-12-11** · [x402 and stablecoins: on Black Friday, shopping agents paid by card](https://www.coindesk.com/business/2026/12/11/ai-agents-went-mainstream-in-2026-but-their-use-of-crypto-was-mostly-limited-to-micropayments-that-might-not-change-in-2027) · [Analysis](https://www.agentic-commerce.sh/en/news/x402-stablecoins-ai-agent-payments-cards/)
- **2026-12-10** · [Shopware Agentic Commerce gets a Meta catalog feed: sold-out products stay in, checkout stays out](https://github.com/shopware/agentic-commerce/pull/405) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-agentic-commerce-meta-catalog-feed-template/)
- **2026-12-10** · [ChatGPT Images gets a Shop button: custom gifts ordered straight from the chat](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) · [Analysis](https://www.agentic-commerce.sh/en/news/chatgpt-images-shop-custom-merchandise/)
- **2026-12-10** · [Google brings UCP checkout to YouTube ads: buying straight from the TV](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/) · [Analysis](https://www.agentic-commerce.sh/en/news/google-ucp-checkout-youtube-ads-merchants/)
- **2026-12-10** · [NRF and PwC launch Trusted Agentic Commerce Initiative: US retailers want a say in the rules](https://nrf.com/media-center/press-releases/nrf-launches-trusted-agentic-commerce-initiative-to-promote-responsible-innovation) · [Analysis](https://www.agentic-commerce.sh/en/news/nrf-trusted-agentic-commerce-initiative-pwc-retailers/)
- **2026-12-10** · [UCP lets shopping agents ask the merchant: similar, goes with, or replacement](https://github.com/Universal-Commerce-Protocol/ucp/pull/1097) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-catalog-recommendations-similar-complementary-substitute/)
- **2026-12-09** · [Trulioo and LoginID: two checks before a shop lets an AI shopping agent in](https://www.financialcontent.com/article/bizwire-2026-12-9-trulioo-and-loginid-partner-to-help-retailers-know-when-to-trust-ai-shopping-agents) · [Analysis](https://www.agentic-commerce.sh/en/news/trulioo-loginid-verify-ai-shopping-agents-retailers/)
- **2026-12-09** · [Qlik survey: one in three US holiday shoppers has let AI check out or plans to](https://www.globenewswire.com/news-release/2026/12/09/3418207/0/en/qlik-survey-1-in-3-u-s-holiday-shoppers-have-let-ai-check-out-for-them-or-plan-to-this-season.html) · [Analysis](https://www.agentic-commerce.sh/en/news/qlik-survey-ai-checkout-holiday-shoppers/)
- **2026-12-09** · [Agentic Commerce Commons: Siri co-founder wants separate buyer and seller agents for shopping](https://www.financialcontent.com/article/bizwire-2026-12-9-new-agentic-commerce-commons-to-establish-open-standards-for-agent-based-shopping) · [Analysis](https://www.agentic-commerce.sh/en/news/agentic-commerce-commons-buyer-seller-agents-standard/)
- **2026-12-09** · [Giga Envoy: an AI shopping agent that operates the retailer’s own app](https://www.prweb.com/releases/giga-launches-envoy-the-ai-shopping-agent-for-every-retailer-302961940.html) · [Analysis](https://www.agentic-commerce.sh/en/news/giga-envoy-ai-shopping-agent-retailer-app/)
- **2026-12-09** · [Shopware Agentic Commerce 2.0.0-beta.2: the first pre-release you can test](https://github.com/shopware/agentic-commerce/releases/tag/v2.0.0-beta.2) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-agentic-commerce-2-0-0-beta-2-pre-release/)
- **2026-12-08** · [Stripe Vault for agents: agent builders get network tokens and their own checkout](https://x.com/danhilltech/status/2130302583176581159) · [Analysis](https://www.agentic-commerce.sh/en/news/stripe-vault-for-agents-network-tokens/)
- **2026-12-08** · [Payments Association report: only one live product lets an AI agent pay without asking](https://paymentsintelligence.foleon.com/payments-intelligence/state-of-agentic-commerce-report-2026/) · [Analysis](https://www.agentic-commerce.sh/en/news/payments-association-state-of-agentic-commerce-2026-report/)
- **2026-12-08** · [Bundeskartellamt on AI agents: who controls what a shopping agent recommends?](https://www.bundeskartellamt.de/SharedDocs/Meldung/DE/Pressemitteilungen/2026/12_07_2026_KI-Agentenpapier.html) · [Analysis](https://www.agentic-commerce.sh/en/news/bundeskartellamt-ai-agents-competition-working-paper/)
- **2026-12-08** · [Botify Agent Journeys lets retailers replay where AI shopping agents get stuck](https://lp.botify.com/agent-journeys) · [Analysis](https://www.agentic-commerce.sh/en/news/botify-agent-journeys-ai-shopping-agent-replay/)
- **2026-12-07** · [Meta Muse launches in Germany and the EU: MediaMarktSaturn and idealo on board, payment via PayPal or Link](https://about.fb.com/de/news/2026/12/muse-startet-in-deutschland-der-persoenliche-ki-agent-den-du-steuerst/) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-germany-eu-launch-merchants/)
- **2026-12-07** · [Shopware 6.7.17.0 lets MCP clients log in with OAuth and serves llms.txt to headless shops](https://developer.shopware.com/release-notes/6.7/6.7.17.0.html) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-6-7-17-mcp-oauth-agent-files/)
- **2026-12-04** · [ChatGPT knows your shop, the shopping agent skips it: in a Black Friday study, one trail leads to the price](https://marksuite.ai/insights/ai-recommends-your-brand-can-it-sell-your-products) · [Analysis](https://www.agentic-commerce.sh/en/news/mark-study-ai-models-shopping-agents-pick-different-retailers/)
- **2026-12-03** · [New York’s financial regulator asks how AI agents prove the customer said yes](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI) · [Analysis](https://www.agentic-commerce.sh/en/news/new-york-dfs-ai-agents-consumer-authorization-rfi/)
- **2026-12-03** · [Microsoft Clarity: about 1 in 500 AI agent sessions included a purchase](https://clarity.microsoft.com/blog/ai-agents-black-friday-cyber-monday) · [Analysis](https://www.agentic-commerce.sh/en/news/microsoft-clarity-ai-agent-sessions-purchase-rates/)
- **2026-12-03** · [NIQ and Similarweb launch Agentic Commerce Measurement for AI shopping](https://nielseniq.com/global/en/news-center/2026/niq-and-similarweb-advance-agentic-commerce-measurement/) · [Analysis](https://www.agentic-commerce.sh/en/news/niq-similarweb-agentic-commerce-measurement/)
- **2026-12-02** · [OpenAI brings dots to ChatGPT Plus and to Europe: what shops should test now](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) · [Analysis](https://www.agentic-commerce.sh/en/news/openai-dots-chatgpt-plus-europe/)
- **2026-12-02** · [Shopware releases Agentic Commerce 1.5.0, the first version without the beta label](https://github.com/shopware/agentic-commerce/releases/tag/1.5.0) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-agentic-commerce-1-5-0-release/)
- **2026-12-02** · [Shopware starts moving its Agentic Commerce extension to UCP PHP SDK v1](https://github.com/shopware/agentic-commerce/pull/399) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-ucp-php-sdk-v1-move/)
- **2026-12-01** · [UCP gets a catalog feed: product data in bulk, price and stock checked live](https://github.com/Universal-Commerce-Protocol/ucp/pull/866) · [Analysis](https://www.agentic-commerce.sh/en/news/ucp-feed-capability-catalog-feeds/)
- **2026-12-01** · [Cyber Monday 2026: AI visits earned twice as much per visit](https://business.adobe.com/resources/holiday-shopping-report.html) · [Analysis](https://www.agentic-commerce.sh/en/news/adobe-cyber-monday-2026-ai-visits-revenue/)
- **2026-12-01** · [Cloudflare Radar: Personal agents browse a lot and rarely reach the cart](https://radar.cloudflare.com/bfcm/2026) · [Analysis](https://www.agentic-commerce.sh/en/news/cloudflare-radar-ai-shopping-agents-black-friday/)
- **2026-11-30** · [Amazon v. Perplexity: for a shopping agent, it now matters whose computer it runs on](https://www.thefashionlaw.com/wp-content/uploads/2026/12/1-amaz-gov.uscourts.cand_.459191.142.0.pdf) · [Analysis](https://www.agentic-commerce.sh/en/news/amazon-v-perplexity-comet-ruling-cloud-agent/)
- **2026-11-30** · [Reuters sent Meta Muse gift shopping: five purchases, 11 dead ends at checkout](https://bdnews24.com/technology/es7sd521x4) · [Analysis](https://www.agentic-commerce.sh/en/news/reuters-meta-muse-shopping-test-checkout/)
- **2026-11-30** · [Shopware’s UCP checkout now runs the payment when an agent completes an order](https://github.com/shopware/agentic-commerce/pull/388) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-ucp-checkout-agent-payments/)
- **2026-11-29** · [AWS AgentCore payments: checkout for merchant agents with Stripe, PayPal and Amazon Pay](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/) · [Analysis](https://www.agentic-commerce.sh/en/news/aws-agentcore-payments-merchant-agent-checkout/)
- **2026-11-27** · [One in four Germans would let an AI buy the Christmas gifts](https://www.bitkom.org/Presse/Presseinformation/Jede-und-jeder-Vierte-wuerde-die-Weihnachtsgeschenke-einer-KI-ueberlassen) · [Analysis](https://www.agentic-commerce.sh/en/news/bitkom-survey-ai-christmas-gifts/)
- **2026-11-27** · [TrueLayer and Papa John’s: An AI agent pays for pizza straight from a bank account](https://truelayer.com/newsroom/announcements/papa-johns-truelayer-agentic-pay-by-bank/) · [Analysis](https://www.agentic-commerce.sh/en/news/truelayer-pay-by-bank-pizza/)
- **2026-11-27** · [mobilezone Mia takes phone shoppers from advice to checkout in chat](https://www.mobilezoneholding.ch/de/investoren/medienmitteilungen.html?rss=Premiere+im+Schweizer+Smartphone-+und+Mobilfunkmarkt%3A+mobilezone+erm%C3%B6glicht+Beratung%2C+Bestellung+und+Bezahlung+direkt+im+Chat) · [Analysis](https://www.agentic-commerce.sh/en/news/mobilezone-mia-chat-checkout/)
- **2026-11-26** · [Mastercard and Debia plan agent shopping pilots through to pickup](https://www.prnewswire.com/apac/news-releases/debia-and-mastercard-sign-mou-to-advance-agentic-commerce-302950485.html) · [Analysis](https://www.agentic-commerce.sh/en/news/mastercard-debia-agent-pay-pilots/)
- **2026-11-25** · [Black Friday 2026: What Forter counts as an agent order](https://ai.forter.com/agentic-bfcm) · [Analysis](https://www.agentic-commerce.sh/en/news/forter-black-friday-ai-agent-orders/)
- **2026-11-25** · [Shopware checks payment options before UCP checkout completion](https://github.com/shopware/agentic-commerce/pull/380) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-ucp-checkout-payment-options/)
- **2026-11-25** · [An agent in ChatGPT buys biscotti and pays with Bitcoin](https://www.globenewswire.com/news-release/2026/11/25/3410633/0/en/agnic-ai-and-gobtc-pay-bring-bitcoin-to-ai-agent-checkout-with-a-live-mainnet-purchase-in-chatgpt.html) · [Analysis](https://www.agentic-commerce.sh/en/news/agnic-bitcoin-biscotti-chatgpt/)
- **2026-11-24** · [Meta Muse can put together a weekly shop at Sainsbury’s](https://corporate.sainsburys.co.uk/news/press-releases/muse-from-meta-gives-customers-even-more-choice-in-how-they-shop-with-sainsbury-s/) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-sainsburys-grocery-shopping/)
- **2026-11-24** · [Wells Fargo sets terms for third party AI agents in online banking](https://www.wellsfargo.com/online-banking/online-access-agreement/) · [Analysis](https://www.agentic-commerce.sh/en/news/wells-fargo-ai-agents-online-banking/)
- **2026-11-24** · [Skills over MCP lets Claude get workflows from its connectors](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · [Analysis](https://www.agentic-commerce.sh/en/news/claude-skills-over-mcp/)
- **2026-11-24** · [Cashfree Wallet lets AI agents pay bills in India](https://www.cashfree.com/cashfree-wallet/) · [Analysis](https://www.agentic-commerce.sh/en/news/cashfree-wallet-ai-agents-bill-payments/)
- **2026-11-23** · [Meta Muse can shop through Walmart’s Agent Gateway](https://www.walmart.com/cp/walmart-agent-gateway/1280482) · [Analysis](https://www.agentic-commerce.sh/en/news/walmart-muse-agent-gateway/)
- **2026-11-23** · [How shopping agents choose what to buy and where to buy it](https://a16z.com/welcome-to-the-b2a-economy-how-agents-buy/) · [Analysis](https://www.agentic-commerce.sh/en/news/a16z-test-shopping-agents-choose-sellers/)
- **2026-11-23** · [PayPal sets refund and seller protection terms for agentic virtual cards](https://www.paypalobjects.com/marketing/ua/OA/agentic-commerce-merchant-vc-tnc/en-US-112326.pdf) · [Analysis](https://www.agentic-commerce.sh/en/news/paypal-agentic-virtual-card/)
- **2026-11-23** · [Google Wallet brings spending context to AI Mode in Search](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/) · [Analysis](https://www.agentic-commerce.sh/en/news/google-wallet-personal-intelligence/)
- **2026-11-20** · [How far can AI agents get in German online shops?](https://i22.ai/agentic-commerce-readiness-studie) · [Analysis](https://www.agentic-commerce.sh/en/news/i22-study-shopping-agents-german-shops/)
- **2026-11-20** · [Black Friday 2026: What AI price comparisons need to see](https://group.dhl.com/en/media-relations/press-releases/2026/nearly-nine-in-ten-shoppers-use-or-plan-to-use-ai-to-find-the-best-price.html) · [Analysis](https://www.agentic-commerce.sh/en/news/black-friday-2026-ai-price-comparison/)
- **2026-11-20** · [Stripe Link Agent Wallet: Retail led spending on Black Friday](https://x.com/ernietedeschi/article/2123852064027471901) · [Analysis](https://www.agentic-commerce.sh/en/news/stripe-link-agent-wallet-black-friday/)
- **2026-11-20** · [Klarna joins Adyen Agentic checkout](https://investors.klarna.com/News--Events/news/news-details/2026/Adyen-Merchants-Can-Now-Offer-Klarna-in-AI-Agent-Checkout/default.aspx) · [Analysis](https://www.agentic-commerce.sh/en/news/adyen-agentic-klarna-checkout/)
- **2026-11-19** · [AWS Marketplace x402 payments: How AI agents buy a single request](https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/) · [Analysis](https://www.agentic-commerce.sh/en/news/aws-marketplace-agentcore-x402/)
- **2026-11-19** · [Walmart reports 129% growth in Sparky usage](https://stock.walmart.com/_assets/_6eff40d47b6de9e4a6d86158aa985c07/walmart/db/938/10001/transcript_management_call/Earnings_Transcript_%28FY27_Q3%29.pdf) · [Analysis](https://www.agentic-commerce.sh/en/news/walmart-sparky-shopping-assistant/)
- **2026-11-19** · [Mastercard and Antom test what AI agents can pay for](https://www.ant-intl.com/en/news/detail/mastercard-and-ant-international-advance-trusted-agentic-commerce-in-asia-pacific/) · [Analysis](https://www.agentic-commerce.sh/en/news/mastercard-antom-agent-pay-singapore/)
- **2026-11-19** · [G2 study: Can merchants identify agent orders?](https://research-hub.g2.com/merchant-readiness-for-agentic-commerce) · [Analysis](https://www.agentic-commerce.sh/en/news/g2-study-identify-ai-agent-orders/)
- **2026-11-18** · [Visa Agentic Ready: Payment providers prepare merchants for AI agents](https://www.mynewsdesk.com/uk/visa/pressreleases/visa-expands-agentic-ready-to-help-scale-trusted-ai-commerce-across-europe-3478924) · [Analysis](https://www.agentic-commerce.sh/en/news/visa-agentic-ready-program/)
- **2026-11-18** · [Meta Muse and Loblaw: From meal planning to grocery checkout](https://about.fb.com/news/2026/11/meta-welcomes-loblaw-as-first-canadian-retail-partner-to-muse/) · [Analysis](https://www.agentic-commerce.sh/en/news/meta-muse-loblaw-grocery-shopping/)
- **2026-11-18** · [Shopware 6.7.16.1 validates custom MCP tool responses](https://developer.shopware.com/release-notes/6.7/6.7.16.1.html) · [Analysis](https://www.agentic-commerce.sh/en/news/shopware-6-7-16-1-mcp/)
- **2026-11-17** · [Razorpay and Meta connect shopping advice and payment in WhatsApp](https://razorpay.com/newsroom/razorpay-goes-live-on-meta-business-agent-enabling-payments-inside-whatsapp-business-app/) · [Analysis](https://www.agentic-commerce.sh/en/news/razorpay-meta-whatsapp/)
- **2026-11-17** · [Lightspark Agent Accounts: A payment account for AI agents](https://www.lightspark.com/news/lightspark/introducing-lightspark-agent-accounts) · [Analysis](https://www.agentic-commerce.sh/en/news/lightspark-agent-accounts/)
- **2026-11-17** · [Klarna tests AI shopping in WhatsApp and iMessage](https://investors.klarna.com/News--Events/news/news-details/2026/From-returns-to-restaurant-bookings-Klarnas-AI-assistant-finds-the-best-product--price-buys-it-for-you-and-you-dont-pay-until-it-arrives-2026-AsJ__j3bx3/default.aspx) · [Analysis](https://www.agentic-commerce.sh/en/news/klarna-ai-assistant-whatsapp-imessage/)
- **2026-11-17** · [Gemini Tasks can shop with Google Pay in the US](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) · [Analysis](https://www.agentic-commerce.sh/en/news/gemini-tasks-google-pay-shopping/)

## Books and long reads

- [Agentic Commerce: The Handbook for Commerce Strategy, Technology and Leadership](https://www.agentic-commerce.sh/book/en/) - Stefan Hamann, 2026. Free online in English and German.
- [Agentic Commerce: Protocols, Standards, and Reference Architectures](https://www.agentic-commerce.sh/library/developers-2026/) - Developer whitepaper, January 2026.
- [Agentic Commerce: How AI Autonomy Will Redefine Ecommerce Competition](https://www.agentic-commerce.sh/library/whitepaper-2025/) - Whitepaper, January 2025.

## Related lists

- [Merit-Systems/awesome-agentic-commerce](https://github.com/Merit-Systems/awesome-agentic-commerce) - x402 and crypto payment rails.
- [xpaysh/awesome-agentic-commerce](https://github.com/xpaysh/awesome-agentic-commerce) - Protocols and platform plugins.
- [bitrefill/awesome-agentic-payments](https://github.com/bitrefill/awesome-agentic-payments) - Agent payment protocols and rails.
- [yifeizhangcs/awesome-agentic-commerce](https://github.com/yifeizhangcs/awesome-agentic-commerce) - Research papers along the commerce pipeline.

## Contributing

Suggestions are welcome as issues or pull requests. A protocol needs a public specification and a named publisher. An implementation needs public source code. Please link the primary source, not a summary of it, and name the publisher.

Out of scope are shop systems and e-commerce platforms, APIs and data sold per call through x402 or MCP, tools for trading crypto or securities, and general SEO, scraping or security tools. New projects are listed once someone other than the author uses them.

This README is generated from one data source, so an accepted suggestion is added to that source and appears here with the next update; the pull request or issue is then closed with a note. Suggestions are reviewed several times a week.

## Licence

[CC0 1.0](LICENSE). Maintained by [Stefan Hamann](https://stefan-hamann.de/).
