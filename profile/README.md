![DOTs AI Labs: liquid mercury with a sound-wave-deformed drop](../assets/hero-banner.png)

# DOTs AI Labs

DOTs AI Labs gives holders free access to a catalog of 448 production AI models in one chat.

DOTs AI Labs is an AI research company on Robinhood Chain. The lab has one product at launch: a chat that gives holders access to a broad catalog of production AI models with no account, no subscription, and no per-use billing.

The product opens on the chat itself. There is no landing page and no plan page. A holder connects a wallet, proves control of that wallet with a signature, and starts a conversation with any model in the catalog.

## The product

DOTs is a single-screen chat at [dots.pm](https://dots.pm).

- One model picker, grouped by provider.
- 448 models in the launch catalog.
- Streaming answers in the browser.
- The mercury drop is the product mark and the live visual state of the interface: it deforms while the system is working.
- Access is the same for every holder. Holding more tokens does not unlock a larger catalog or better terms.

## Access

Access is controlled by a holder gate, not by accounts.

1. Connect a wallet.
2. Sign the ownership message. The signature is free and moves no funds.
3. The server checks the wallet balance on Robinhood Chain.
4. A balance of at least 1 $DOTs opens the chat.

The balance is re-checked on a schedule during an open session. If the balance falls below 1 $DOTs, the session closes at the next check. The site never asks for a seed phrase or a private key, and DOTs does not take custody of holder funds.

Full detail: [Access and limits](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md).

## The fee loop

$DOTs carries a 4% trading fee. The fee split is public: it is set in the token design and repeated in every DOTs document that describes it:

| Destination | Share | Purpose |
| --- | --- | --- |
| Inference fund | 3% | Pays for holder inference |
| Pons | 1% | Launch platform fee |
| **Total** | **4%** | |

The loop is the business model: trading funds the fund, the fund pays for inference, and usage is the reason to hold.

```mermaid
flowchart LR
    A[Trading activity] --> B[4% trading fee]
    B --> C[3% to the inference fund]
    B --> D[1% to Pons]
    C --> E[Inference capacity]
    E --> F[Holders chat with any model in the catalog]
    F --> G[Usage is the reason to hold]
    G --> A
```

Free does not mean unlimited. Per-wallet rate limits run server-side so one heavy user cannot drain capacity that belongs to every holder. Limits are equal for every holder and are tuned to the capacity of the inference fund. The full policy is in [Fees](https://github.com/dots-ai-labs/dots-app/blob/main/docs/fees.md).

## Repositories

| Repository | Contents |
| --- | --- |
| [dots-app](https://github.com/dots-ai-labs/dots-app) | The chat application: interface, holder gate, gateway adapter, rate limits, and product documentation. |
| [dots-models](https://github.com/dots-ai-labs/dots-models) | The model catalog as a lab document: provider groups, named launch models, and the rules for adding models. |
| dots-app/docs | The operating documents: [access](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md), [fees](https://github.com/dots-ai-labs/dots-app/blob/main/docs/fees.md), [models](https://github.com/dots-ai-labs/dots-app/blob/main/docs/models.md), and [security](https://github.com/dots-ai-labs/dots-app/blob/main/docs/security.md). |

## Status

Live at launch, December 21, 2026:

- Chat application at dots.pm: a single screen, no landing page.
- 448 model catalog in one picker, grouped by provider.
- Holder gate: hold at least 1 $DOTs.
- Server-side per-wallet rate limits, equal for every holder.
- Fee loop active: 3% inference fund, 1% Pons.

## Principles

- **The chat is the product.** The chat is the first screen. There is no landing page in front of it.
- **One offer.** Free inference for holders. No subscriptions, no credits, no pay-per-use.
- **Equal access.** Every holder gets the same catalog and the same limits.
- **Plain documents.** Fees, limits, and the gate are documented publicly, in this organization, before anyone has to ask.

## Links

- Site: [dots.pm](https://dots.pm)
- X: [@dots_labs](https://x.com/dots_labs)
- Application: [github.com/dots-ai-labs/dots-app](https://github.com/dots-ai-labs/dots-app)
- Catalog: [github.com/dots-ai-labs/dots-models](https://github.com/dots-ai-labs/dots-models)
- Token: $DOTs on Robinhood Chain. The contract address is published at launch on the site and on X.
