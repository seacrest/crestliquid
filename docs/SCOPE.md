# CrestLiquid MVP Scope

## Overview

This document defines the scope for the CrestLiquid MVP — a fully on-chain order book perpetuals exchange. The MVP focuses on delivering core trading functionality with a minimal feature set to achieve market entry quickly.

## Vision Alignment

The MVP directly supports the vision: "Build the premier fully on-chain order book perpetuals exchange, delivering centralized-exchange speed and user experience with decentralized transparency and self-custody."

## Core User Journey

1. **Account Creation**: User generates a wallet and deposits funds to the smart contract
2. **Market Discovery**: User views available perpetual markets (BTC-USD, ETH-USD)
3. **Trading**: User places orders (limit/market), manages positions, and monitors PnL
4. **Settlement**: Positions are settled with on-chain verification

## MVP Features (Max 3)

### 1. On-Chain Order Book
- Fully on-chain order book with matching engine
- Support for limit orders and market orders
- Real-time order book state visible on-chain
- Target latency: <100ms for order matching

### 2. Position Management
- Open/close perpetual positions
- Position tracking with real-time PnL
- Basic leverage support (up to 10x)
- Self-custody: users retain control of funds

### 3. Trading APIs
- REST API for order placement, cancellation, modification
- Position management endpoints
- Market data endpoints (order book, trades, prices)
- API key authentication

## Explicit Non-Goals

| Category | Non-Goal | Rationale |
|----------|----------|-----------|
| Trading | Spot trading | Focus on perpetuals only |
| Trading | Leverage >10x | Risk management |
| Onboarding | Fiat on/off ramps | Regulatory uncertainty |
| Platform | Mobile applications | Web-first strategy |
| Chain | Cross-chain bridging | Single-chain deployment |
| Governance | Governance token | Protocol first |
| Features | Advanced order types | OCO, TWAP, stop-loss in v2 |
| Features | Liquidation bot | Manual liquidation initially |
| Features | Fee sharing/referrals | Deferred to v2 |

## Technical Constraints

- Single blockchain deployment
- Maximum 3 trading pairs at launch
- Manual market creation (no governance voting)
- Basic risk limits (position size caps)

## Success Criteria

| Metric | Target | Notes |
|--------|--------|-------|
| Order execution | <100ms | Critical UX metric |
| System uptime | 99.9% | Target availability |
| Supported pairs | 3 | BTC, ETH, one alt |
| Max leverage | 10x | Risk cap |

## Out of Scope for MVP (Future Phases)

- Advanced order types (stop-loss, OCO, TWAP)
- Liquidation bots and automated hedging
- Cross-chain bridging
- Fiat on/off ramps
- Mobile applications
- Governance and token
- Fee sharing and referrals
- Trading competitions and rewards
- Copy trading
- Analytics dashboard

## Sign-Off

This scope has been reviewed and approved for MVP development.

| Role | Name | Date |
|------|------|------|
| CEO | | |
| Product Owner | | |
| Engineer | | |
