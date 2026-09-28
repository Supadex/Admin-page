***REMOVED*** SupaDex Admin & Governance Architecture (`/admin`)

***REMOVED******REMOVED*** 1. Executive Summary
The **SupaDex Admin Portal** is the operational console for protocol guardians, DAO operators, and market makers to initialize pools, configure multi-curve parameters, calibrate Dynamic LVR decay rates, monitor emergency circuit breakers, and collect protocol fees.

---

***REMOVED******REMOVED*** 2. Directory Structure & Module Breakdown

```
admin/src/
├── assets/                  ***REMOVED*** Administrative icons, system badges
├── components/
│   ├── ui/                  ***REMOVED*** Shared Apple-minimalist UI Primitives (Button, Modal, Card, Table, etc.)
│   ├── admin/               ***REMOVED*** Domain-specific Admin Components
│   │   ├── CircuitBreaker/  ***REMOVED*** 4-tier emergency trigger toggles and status indicators
│   │   ├── PoolWizard/      ***REMOVED*** Multi-step pool creation & curve parameter configurator
│   │   ├── LVRCalibrator/   ***REMOVED*** Volatility decay half-life and spread tuning curves
│   │   ├── FeeCollector/    ***REMOVED*** Protocol fee claims withdrawal console
│   │   └── HookInspector/   ***REMOVED*** Gas limit, whitelist status & hook byte code explorer
│   └── layout/              ***REMOVED*** Admin Shell (Collapsible Sidebar, Header, Breadcrumbs)
├── config/                  ***REMOVED*** Admin app configuration, guardian multisigs, RPC endpoints
├── constants/               ***REMOVED*** Contract ABIs, CircuitBreaker addresses, Timelock addresses
├── context/                 ***REMOVED*** AdminAuthContext, ThemeContext, AlertContext
├── hooks/
│   ├── useTheme.ts          ***REMOVED*** Light / Dark theme controller
│   ├── useCircuitBreaker.ts ***REMOVED*** Emergency pause state reading and trigger dispatch
│   ├── usePoolFactory.ts    ***REMOVED*** Pool initialization with CLAMM, BinAMM, and Stable curves
│   ├── useLVRConfig.ts      ***REMOVED*** Read/write dynamic fee decay parameters
│   └── useProtocolFees.ts   ***REMOVED*** Treasury claim balances and withdrawal actions
├── pages/                   ***REMOVED*** Lazy-Loaded Admin Routes
│   ├── Dashboard/           ***REMOVED*** Protocol health overview, active pools, emergency status
│   ├── Pools/               ***REMOVED*** Pool directory, parameter editor, liquidity depth
│   ├── CreatePool/          ***REMOVED*** Pool Initialization Wizard
│   ├── CircuitBreaker/      ***REMOVED*** 4-Tier Emergency Pause Controls & Guardian Management
│   ├── LVRSettings/         ***REMOVED*** Dynamic LVR Engine & Volatility Oracle Parameters
│   ├── Fees/                ***REMOVED*** Protocol Fee Treasury Claim Console
│   └── Hooks/               ***REMOVED*** Hook & Plugin Dispatcher Registry
├── providers/               ***REMOVED*** Web3, Auth, Theme, QueryClient Providers
├── routes/                  ***REMOVED*** Admin routes with RBAC guards & Suspense boundaries
├── types/                   ***REMOVED*** TypeScript interfaces for Admin, Governance, and Pool Keys
└── utils/                   ***REMOVED*** Formatting, BigInt calculations, permission checks
```

---

***REMOVED******REMOVED*** 3. Emergency Circuit Breaker Architecture

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              4-TIER CIRCUIT BREAKER SYSTEM                             │
├─────────────────┬──────────────────────────────────┬───────────────────────────────────┤
│ Tier Level      │ Target Scope                     │ Allowed Actions When Triggered    │
├─────────────────┼──────────────────────────────────┼───────────────────────────────────┤
│ Tier 0 (Normal) │ Protocol Operates Normally       │ All Swaps, Liquidity, Plugins OK  │
│ Tier 1 (Hook)   │ External Hooks Isolated          │ Native Swaps OK, Hooks Bypassed   │
│ Tier 2 (Curve)  │ Specific Curve Engine Paused     │ Other Curves OK, Withdrawals OK   │
│ Tier 3 (Global) │ Full Protocol Lock (Emergency)   │ Withdrawals Only, Swaps Frozen    │
└─────────────────┴──────────────────────────────────┴───────────────────────────────────┘
```
