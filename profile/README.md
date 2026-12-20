![DOTs: the mercury drop over the chat](../assets/hero-banner.png)

<p align="center"><img src="../assets/drop-mark.png" width="72" alt="The DOTs mercury drop mark"></p>

# DOTs

Every major model in one chat, free for holders: connect your wallet, hold 1 $DOTs, and chat. Trading fees pay for the inference.

DOTs is one product: a chat at [dots.pm](https://dots.pm) that gives holders access to a catalog of 448 models from 57 providers, with no account, no subscription, and no per-use billing. The product opens on the chat itself. There is no landing page and no plan page. A holder connects a wallet, proves control of that wallet with a signature, and starts a conversation with any model in the catalog.

## The product

DOTs is a single-screen chat at [dots.pm](https://dots.pm).

- One model picker, grouped by provider.
- 448 models from 57 providers in the launch catalog.
- Streaming answers in the browser.
- The mercury drop is the product mark. The interface background is a looping video of it.
- Access is the same for every holder. Holding more tokens does not unlock a larger catalog or better terms.

## Access

Access is controlled by a holder gate, not by accounts.

1. Connect a wallet.
2. Sign the ownership message. Signing costs nothing and moves no funds.
3. The server checks the wallet balance on Robinhood Chain.
4. A balance of at least 1 $DOTs opens the chat.

The balance is re-checked on a schedule during an open session. If the balance falls below 1 $DOTs, the session closes at the next check. The site never asks for a seed phrase or a private key, and DOTs does not take custody of holder funds.

Full detail: [Access and limits](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md).

## The fee loop

Trading $DOTs carries a 4% fee: 3% to the inference fund, 1% to Pons. The split is public: it is set in the token design and repeated in every DOTs document that describes it.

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
| [dots-app](https://github.com/dots-ai-labs/dots-app) | The chat application: interface, holder gate, API, rate limits, and product documentation. |
| [dots-models](https://github.com/dots-ai-labs/dots-models) | The model catalog as a public record: provider groups, the full model list, and the rules for adding models. |
| [dots-ai-labs](https://github.com/dots-ai-labs/dots-ai-labs) | Project hub: what DOTs is, the documentation map, and the launch record. |
| dots-app/docs | The operating documents: [access](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md), [fees](https://github.com/dots-ai-labs/dots-app/blob/main/docs/fees.md), [models](https://github.com/dots-ai-labs/dots-app/blob/main/docs/models.md), and [security](https://github.com/dots-ai-labs/dots-app/blob/main/docs/security.md). |

## Status

Pre-launch. The chat, the catalog and the holder gate are built and public at dots.pm. The chat opens at token launch: Monday, December 21, 2026, 12:00 PM (America/Caracas).

- Chat application at dots.pm: a single screen, no landing page.
- 448 models from 57 providers in one picker, grouped by provider.
- Holder gate: hold at least 1 $DOTs.
- Server-side per-wallet rate limits, equal for every holder.
- Fee loop from launch: 3% to the inference fund, 1% to Pons.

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
- Token: $DOTs on Robinhood Chain. The contract address is published at token launch on the site and on X.
