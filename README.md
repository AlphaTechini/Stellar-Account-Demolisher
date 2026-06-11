# Account Demolisher

A production-ready web tool that allows users to cleanly close a Stellar account. It handles the entire demolition workflow: closing open positions (offers, LP stakes, DeFi positions), removing trustlines, clearing data entries, stripping extra signers, claiming claimable balances, converting all tokens to XLM, and merging the account to send all funds to a target destination.

Unlike the existing [stellar.expert/demolisher](https://stellar.expert/demolisher) (built by Orbit Lens) which at the time of creating this file is no more, this tool adds **Soroban DeFi protocol support**, covering the full spectrum of both classic Stellar operations and modern smart contract positions.

## Architecture

The system follows a **client-first, non-custodial architecture**. All sensitive operations (signing, key management) happen in the browser. The backend provides read-only data aggregation and routing intelligence and never handles keys, signs transactions, or holds user funds.

### Components

- **Frontend**: SvelteKit SPA with client-side transaction building and signing
- **Backend** (planned): Go read-only aggregation service on GCP Cloud Run
- **RPC Provider**: QuickNode (Horizon + Stellar RPC endpoints)
- **Deployment**: Frontend on Vercel, Backend on GCP Cloud Run

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend framework | Svelte 5 + SvelteKit |
| Styling | Tailwind CSS v4 |
| Language | TypeScript |
| Package manager | pnpm |
| Deployment | Vercel (`@sveltejs/adapter-vercel`) |
| Backend (planned) | Go on GCP Cloud Run |
| RPC | QuickNode (Horizon + Stellar RPC) |
| DeFi APIs | Soroswap, Blend, Aquarius, Phoenix |

## Features

### Account Pre-Checks
- Detect active sponsorships on the account
- Identify multi-signature schemes and threshold configurations
- Report blockers before demolition begins

### Account Cleanup
- Remove all trustlines (requires zero balance)
- Remove all data entries
- Optionally claim selected claimable balances

### Position Closure
- Batch-cancel all open DEX offers (classic Stellar DEX)
- Withdraw liquidity from AMM/LP pools
- Close Soroban DeFi positions (Blend, Aquarius, Soroswap)

### Asset Conversion
- Calculate best routing for token-to-XLM conversion
- Execute trades via Stellar DEX or integrated DEX aggregators (Soroswap API)
- Handle Soroban SAC tokens through Soroban-compatible routing

### Account Merge
- Create temporary mediator account for CEX targets
- Submit `ACCOUNT_MERGE` to forward all XLM
- Mediator self-merges to recover its reserve

### Safety
- Client-side signing only (keys never leave the browser)
- Simulation mode via Stellar RPC `simulateTransaction`
- Step-by-step preview with expected outcomes and fees
- Checkpoint system after each phase (continue or abort)
- Recovery instructions if the process is interrupted

## Project Structure

```
Frontend/
├── src/
│   ├── lib/
│   │   ├── assets/          # Static assets (favicon, etc.)
│   │   └── components/      # Shared components
│   │       ├── Sidebar.svelte
│   │       └── ThemeToggle.svelte
│   └── routes/
│       ├── +page.svelte                 # Introduction / Overview
│       ├── +layout.svelte               # Root layout with sidebar
│       ├── layout.css                   # Global styles
│       ├── definitions/+page.svelte     # Key Stellar concepts
│       ├── dev-rant/+page.svelte        # Research thought process
│       ├── requirements/+page.svelte    # Functional requirements
│       ├── technical-implementation/+page.svelte  # Architecture & flows
│       ├── hosting-platforms/+page.svelte         # Deployment targets
│       ├── external-services/+page.svelte         # APIs & integrations
│       ├── programming-languages/+page.svelte     # Language choices
│       └── sdks-libraries/+page.svelte            # SDKs & tooling
├── static/                # Static files served as-is
├── package.json
├── svelte.config.js
├── vite.config.ts
└── tsconfig.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (latest LTS)
- [pnpm](https://pnpm.io/) package manager

### Installation

```sh
pnpm install
```

### Development

```sh
pnpm dev
```

This starts the Vite dev server. Open the URL shown in the terminal (typically `http://localhost:5173`).

### Build

```sh
pnpm build
```

### Preview Production Build

```sh
pnpm preview
```

### Type Check

```sh
pnpm check
```

### Lint & Format

```sh
pnpm lint       # Check formatting and linting
pnpm format     # Auto-fix formatting issues
```

## Site Navigation

The site is structured as an interactive technical specification with the following sections:

1. **Introduction** - Project overview, problem statement, and purpose
2. **Definitions** - Key Stellar concepts and terminology (with skip option)
3. **Dev Rant** - Research journey and thought process behind architectural decisions
4. **Requirements** - Core functional requirements from the RFP
5. **Technical Implementation** - Architecture, transaction flows, Soroban integration, safety patterns
6. **Hosting Platforms** - Deployment strategy (Vercel for frontend, GCP for backend)
7. **External Services** - RPC providers, DeFi APIs, wallet integrations, DEX routing

## External Services Used

### RPC Provider
- **QuickNode** - Managed Stellar access (Horizon + Stellar RPC). Free tier: 10M API credits/month.

### DeFi Protocols
- **Soroswap** - DEX aggregator with swap routing API (`api.soroswap.finance`)
- **Blend** - Decentralized lending/borrowing protocol
- **Aquarius** - AMM / liquidity protocol on Soroban
- **Phoenix** - Soroban-based DEX (via Soroswap aggregator)
- **Stellar Classic DEX (SDEX)** - Native decentralized exchange

### Wallet Support
- **Freighter** - Official SDF wallet
- **Lobstr** - Multi-chain wallet with built-in merge tool
- **Albedo** - Delegated signer and keystore by Stellar Expert
- Direct secret key input (client-side only)

## Design Decisions

### Why SvelteKit?
- Lower CVE count than React ecosystem (4 vs 12, including 2 critical in React)
- Excellent reactivity with Svelte 5 runes
- Native SSR/SSG support via adapters
- Smaller bundle size

### Why Go for Backend?
- Native concurrency model (goroutines)
- Performance over JavaScript/TypeScript alternatives
- Production readiness for infrastructure services
- Excellent developer experience

### Why QuickNode?
- Better Stellar documentation than alternatives
- Both Horizon and Stellar RPC endpoints
- Free tier gives 10x more requests than NowNodes
- Strong dashboard and API credit tracking

### Why GCP for Backend?
- Cloud Run scales to zero when idle (cost-effective)
- Strong Go runtime support
- Built-in CI/CD with Cloud Build
- Secret Manager for API keys

## Security

- **Non-custodial**: All signing happens in the browser
- **No key transmission**: Secret keys never leave the client
- **Client-side XDR building**: Transactions constructed locally
- **Simulation before submission**: `simulateTransaction` for preview
- **Multi-step confirmations**: Users must approve each destructive phase

## License

Permissive open-source license (MIT or Apache 2.0, TBD).

## Related

- [stellar.expert/demolisher](https://stellar.expert/demolisher) - Existing account demolition tool by Orbit Lens (no Soroban support)
- [Stellar Developer Docs](https://developers.stellar.org/docs)
- [Soroswap Docs](https://docs.soroswap.finance/)
- [Blend Docs](https://docs.blend.capital/)
