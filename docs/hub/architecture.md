# Hub Architecture

The LiveBetter Hub manages four internal pillars:

1. **Services** — AI-driven actionable services
2. **Data** — BSO-compliant data infrastructure
3. **Virtual Assistant** — LLM-powered Wiki assistant (T4.4)
4. **Community of Practice** — Stakeholder engagement and training

The Hub utilizes **Decentralized Smart Contracts** to ensure secure, transparent, and reliable interactions between these components.

## High-Level Architecture

```
┌─────────────────────────────────────────────────┐
│                 LiveBetter Hub                   │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Services │ │   Data   │ │Virtual Assistant │ │
│  └──────────┘ └──────────┘ └──────────────────┘ │
│  ┌──────────────────────────────────────────────┐│
│  │         Community of Practice                ││
│  └──────────────────────────────────────────────┘│
│  ┌──────────────────────────────────────────────┐│
│  │      Decentralized Smart Contracts           ││
│  └──────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘
         │                          │
    ┌────▼────┐              ┌──────▼──────┐
    │ EU BSO  │              │  End-Users  │
    └─────────┘              └─────────────┘
```
