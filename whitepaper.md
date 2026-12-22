# PHI Token Whitepaper

**Version 0.2 — Draft**
**Network:** Pi Network
**Token:** PHI (Φ)
**Status:** In development and preparation for Pi Testnet

> This document describes a project under development. PHI has not been launched on Pi Mainnet. Nothing in this document is a promise of profit, appreciation, liquidity or investment return.

## 1. Introduction

PHI is inspired by Phi, the golden number and the golden ratio — a mathematical proportion found in geometry, art, architecture and patterns in nature.

The project is being developed for the Pi Network. At this stage, Pi Network is the only network planned for PHI.

## 2. Problem and opportunity

Many people encounter the golden ratio as an abstract concept, without an interactive way to learn where it appears or how it works. At the same time, ecosystem tokens need a real product and a clear reason to exist inside that product.

PHI proposes to connect education, participation and rewards in a Pi application.

## 3. Proposed utility

The initial product direction is an educational app about Phi and the golden ratio, designed for use inside Pi Browser.

Planned features include:

- Short lessons about Phi, Fibonacci, geometry, art and nature
- Missions and challenges
- Quizzes and visual exercises
- Levels and progress tracking
- Community rankings
- PHI rewards for verified learning and participation
- Future access to special content, events or community activities using PHI

Missions and challenges will be implemented in the application and validated by its backend. They are not automatic features provided by Pi Network.

## 4. How rewards are expected to work

1. The Pioneer signs in through Pi authentication.
2. The Pioneer completes a lesson, mission or challenge.
3. The backend validates the result and checks reward limits.
4. Eligible rewards are recorded by the application.
5. When PHI distribution is active, the Pioneer must enable a PHI trustline in Pi Wallet before receiving PHI.
6. Rewards can then be distributed from the project distributor wallet, subject to the final token design and Pi Network rules.

Anti-abuse controls are required, including one-time mission completion where appropriate, daily or seasonal reward caps, server-side answer validation and monitoring for automated or repeated abuse.

## 5. Token supply and distribution

The planned maximum supply is fixed at **161,803,398 PHI**, derived from φ ≈ 1.6180339887 × 100,000,000 and rounded down to a whole number of tokens.

| Allocation | Percentage | Amount |
|---|---:|---:|
| App rewards — lessons, missions and challenges | 50% | 80,901,699 PHI |
| Ecosystem and partnerships | 20% | 32,360,680 PHI |
| Future liquidity | 15% | 24,270,510 PHI |
| Team and development | 10% | 16,180,340 PHI |
| Project reserve | 5% | 8,090,169 PHI |
| **Total** | **100%** | **161,803,398 PHI** |

### Allocation rules

- **App rewards (50%)** will be released gradually for verified learning and participation, with per-user and per-period caps enforced by the backend.
- **Ecosystem and partnerships (20%)** may support content, translations, schools, communities and future integrations.
- **Future liquidity (15%)** is reserved for an official Pi launch mechanism, such as Launchpad or DEX liquidity, under the Pi rules in force at that time.
- **Team and development (10%)** is reserved for the project team and development. No release schedule is defined in this version; future decisions about holding, using or selling this allocation remain with the project owner, subject to Pi Network rules and applicable law.
- **Project reserve (5%)** may cover contingencies, audits and operating costs, with public reporting of its use.

### Issuance rules

- The supply is fixed: after the initial issuance, no new PHI should be created.
- Issuer and distributor wallets must remain separate.
- The distributor wallet pays app rewards; public wallet addresses and transaction records should be published.
- Locking the issuer account after issuance will be evaluated and documented before Mainnet, subject to Pi Network rules and tooling.
- Pi Testnet will use a separate, small test issuance. Testnet PHI and Test-Pi have no Mainnet value and are not part of the Mainnet supply above.

## 6. Development plan

### Phase 1 — Foundation

- Organize the GitHub repositories and documentation
- Publish this whitepaper draft
- Publish the official PHI logo
- Define the first version of the educational app

### Phase 2 — Pi Testnet

- Create issuer and distributor testnet wallets
- Establish the distributor trustline for PHI
- Issue an initial test amount
- Set the issuer home domain
- Publish `/.well-known/pi.toml`
- Verify PHI in Pi Wallet on Testnet
- Test transfers and liquidity mechanisms with Test-Pi

### Phase 3 — Application

- Register the Testnet app in the Pi Developer Portal
- Build lessons, missions, challenges and progress tracking
- Integrate Pi authentication
- Test the complete flow in Pi Browser/Sandbox
- Collect feedback from initial users

### Phase 4 — Mainnet preparation

- Complete the whitepaper and review the final allocation terms
- Publish the official website
- Demonstrate a working product and real utility
- Review the current Pi Launchpad rules before any Mainnet launch
- Review security, legal and tax requirements

## 7. Security principles

- Wallet passphrases, secret seeds and private keys must never be published or committed to GitHub.
- Server API keys and credentials must never be exposed in client-side code.
- Only public wallet addresses and transaction records should be published.
- Reward rules must be enforced by the backend, not only by the user interface.
- Project communications must never promise profit or appreciation.

## 8. Risks and limitations

- Pi Network features, Launchpad rules and timelines may change.
- Testnet tokens and Test-Pi have no Mainnet value.
- A token without an active product and community may have no practical utility or liquidity.
- Regulatory and tax treatment may vary by country.
- Wallet security depends on the safe storage of secret credentials by their owners.

## 9. Official links

- Main repository: https://github.com/v4lm1r83/tokenphi
- Roadmap: https://github.com/v4lm1r83/tokenphi/blob/main/ROADMAP.md
- Testnet repository: https://github.com/v4lm1r83/tokenphitestnet
- Official logo: https://github.com/v4lm1r83/tokenphi/blob/main/assets/phi-logo.png

## 10. Conclusion

PHI aims to turn the golden ratio into an interactive learning experience inside the Pi ecosystem. The project will proceed product-first: build and test the application and token mechanics on Pi Testnet before preparing any Mainnet launch.
