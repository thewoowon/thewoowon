# Won Woo

**Frontend / Product Engineer**

*Building reliable product systems through explicit state, lifecycle, and operational boundaries.*

Frontend-focused full-stack engineer with **5+ years of experience** across financial services, healthcare, manufacturing, and independently operated products.

I design systems where frontend engineering extends beyond rendering screens — into state transitions, third-party SDK lifecycles, failure recovery, data integrity, and measurable business outcomes.

**2026 WAIFC Young Academic Award — 2nd Place (Top 3 Finalist)**

Presented research on AI agent governance at the WAIFC Annual General Meeting in Busan, South Korea.

[Portfolio](https://thewoowon.com) · [GitHub](https://github.com/thewoowon) · [Email](mailto:thewoowon@gmail.com)

---

## Engineering at a Glance

| Impact | Result |
|---|---|
| Ad integration | **3 days → under 1 hour** per page |
| Advertising revenue | **KRW 6.9M/month** in new revenue from NAM integration |
| Product operations | **765 active customers / 30 days**, across 6 consistently active stores |
| Data recovery | **54 affected customer accounts fully restored** |
| Mobile products | **6 published mobile applications** |
| AI product competitions | **7 awards, including 5 first-place finishes** |

*Metrics are based on internal operational data, production logs, and official competition results.*

---

## Engineering Philosophy

### Boundary-First Frontend

I believe frontend architecture begins before component design.

A screen is the visible output of a system. What determines its reliability is how responsibilities, states, and failures are separated.

I focus on five boundaries:

**01. Domain Logic / UI**

Business rules should remain explicit and testable rather than being scattered across rendering components.

**02. Server State / Client State**

Remote data, local interactions, and asynchronous transitions have different ownership and consistency requirements.

**03. External SDK / Internal Runtime**

Third-party SDKs have their own initialization, rendering, failure, and recovery behavior. Their lifecycle should not implicitly control the application's lifecycle.

**04. Navigation / Screen Lifecycle**

Tabs, stacks, WebViews, and native transitions must have clear ownership. Navigation problems are often architectural problems rather than styling bugs.

**05. Product Operations / Deployment**

Campaigns, content, and operational policies should be independently configurable where appropriate, without requiring unnecessary application releases.

The principle is simple:

**Good architecture makes state transitions, failure paths, and the next change predictable.**

---

## Selected Engineering Work

### 01. KB Kookmin Bank — Common Ad Runtime `useAd`

**Frontend Architecture · Hybrid WebView · Advertising Infrastructure**

At KB Kookmin Bank, I designed and implemented a common advertising runtime for mobile banking benefit and reward surfaces.

Previously, each new advertising placement required developers to implement ad integration independently, resulting in duplicated logic, inconsistent rendering policies, and approximately three days of development per page.

I designed `useAd` as a shared runtime responsible for:

- Ad requests and response normalization
- Type-specific rendering for banners, icons, cards, buttons, and swipers
- Viewport-based impression tracking with `IntersectionObserver`
- A three-stage advertising waterfall: `DMP → House Banner → Buzzvil NAM`
- No-fill handling and fallback policies
- House-banner eligibility, frequency, and exposure restrictions
- WebView re-entry, refresh, and rendering lifecycle management

**Engineering decisions**

- Separated advertising policies from individual pages.
- Managed external SDK instances per container using `WeakMap`.
- Used `MutationObserver` to detect asynchronous rendering completion.
- Distinguished `preserveNam` from `refreshNam` to handle re-entry and explicit refresh differently.
- Introduced rendering locks to prevent overlapping Pull-to-Refresh pipelines.
- Preserved existing content until replacement assets were successfully preloaded, preventing layout shifts during ad transitions.

**Impact**

- Reduced ad integration development from **3 days to under 1 hour per page**.
- Supported **7 additional advertising placements** after the first runtime release.
- Buzzvil NAM integration generated **KRW 6.9M in new monthly advertising revenue**, measured in May 2026.

*The development-time comparison excludes planning, QA, and deployment.*

The central design decision was to stop treating advertisements as isolated UI components and instead model them as a runtime with explicit lifecycle and recovery policies.

---

### 02. Dentium — Cloud Dental EMR

**State Machines · Authorization Architecture · Full-Stack Engineering**

At Dentium, I contributed to migrating an on-premises dental EMR system to web and desktop applications.

My primary responsibilities covered the reception desk and clinical chart sections.

**Clinical workflow modeling**

Proposed adopting `XState` and designed a finite-state machine representing the patient journey from appointment and check-in through treatment, payment, and completion.

Integrated WebSocket-based synchronization so reception and clinical staff could observe consistent patient states.

**Authentication and execution authorization**

Designed a three-token architecture using `Access`, `Refresh`, and `Execute` tokens.

Authentication and session management were separated from the authorization required to operate the EMR, accounting for staff roles and hospital subscription status.

Implemented server-side validation through NestJS middleware and reusable frontend authorization hooks.

**End-to-end billing**

Independently implemented insurance-aware treatment fee calculation, from the user interface through business logic and database persistence.

This work contributed to advancing the health-insurance claim review application schedule by **two weeks**.

This project reinforced an important lesson:

**Complex business workflows become easier to maintain when valid states and transitions are explicitly defined.**

---

### 03. Pointo — An Independently Operated Product

**React Native · Firebase · Product Engineering · Data Integrity**

Pointo is a digital stamp and loyalty service I built to replace paper coupons at physical stores.

Customers can collect stamps without installing an application, while store operators manage transactions through dedicated devices.

I lead the product's engineering, deployment, and operations, collaborating with a designer.

**Production metrics — October 21, 2026**

- **765** active customers over 30 days
- **374** customers with at least two visits in 30 days
- **6** consistently active stores

**Engineering challenges**

A production race condition allowed stamp updates to overwrite data before existing records had finished loading.

A single customer report led me to audit transaction histories and identify **54 affected customers**.

I introduced:

- Read-before-write guards to prevent premature updates
- Firestore security rules that reject invalid state regressions
- Transaction log analysis and recovery procedures
- Post-deployment data integrity verification
- Progressive security-rule migration to preserve compatibility with existing store devices

All 54 affected accounts were restored.

Beyond engineering, Pointo exposed the difference between product adoption and product retention.

Analyzing merchant onboarding and store activity taught me to distinguish problems solvable through software from those requiring distribution, sales, or operational changes.

**A technically functional product is not necessarily a product people will adopt.**

---

### 04. React Native — Native Lifecycle and Navigation

**React Navigation · Android · iOS · Native Dependencies**

Across published mobile products, I have investigated issues that could not be resolved through ordinary component-level debugging.

Representative cases include:

- **Navigation:** Restructured tab and full-screen stacks to eliminate intermittent tab-bar rendering defects.
- **Android:** Resolved a native crash caused by conflicting `play-services-location` versions.
- **iOS Maps:** Fixed missing map tiles by aligning the map library with the Fabric architecture.
- **iOS Memory:** Traced repeated bitmap allocation to an SVG background component and eliminated a navigation-related memory leak.

My approach is to reproduce the failure, isolate its ownership boundary, identify the underlying lifecycle or dependency conflict, and validate the correction on real devices.

---

## AI Engineering & Research

I use AI coding agents to accelerate implementation, while retaining responsibility for architecture, correctness, security, and production validation.

For Pointo, **88 of 100 reviewed commits** were developed with Claude Code assistance.

AI-assisted changes to production systems are subject to additional safeguards, including database previews, backups, security-rule testing, and integrity checks.

### Selected Recognition

- **2026 WAIFC Young Academic Award — 2nd Place**  
  Research on supervisory observability and governance for AI agents across international financial centers.

- **2026 Fast Builderthon — Grand Prize**  
  *Trust*: A security assessment platform for services built with AI coding tools.

- **2025 News Big Data Hackathon — Grand Prize**  
  *Safeguard AI*: An AI-driven phishing response training platform with text and voice simulations.

- **2025 Us:Code Hackathon — Grand Prize**  
  *Dream Farm*: A digital settlement roadmap service addressing regional depopulation.

My broader AI interests include agent observability, verification, structured reasoning, and applying AI to operationally constrained environments.

---

## Technical Focus

**Frontend & Mobile**

TypeScript · JavaScript · React · Next.js · React Native · React Navigation · Web Components · Storybook

**State & Runtime Architecture**

XState · WebSocket · GraphQL / Apollo · Hybrid WebView · SDK Lifecycle Management

**Backend & Data**

NestJS · FastAPI · PostgreSQL · MySQL · Firebase / Firestore · Cloud Functions

**AI-Assisted Engineering**

Claude Code · LLM Integration · RAG · AI Output Verification · Agentic Workflows

---

## What I Optimize For

I care about systems that remain understandable after the initial implementation.

That means designing for:

- Explicit state ownership and transitions
- Predictable rendering under asynchronous conditions
- Recoverable failures and operational visibility
- Safe integration with third-party dependencies
- Maintainable business logic
- Measurable product outcomes

**I build products with the assumption that production will eventually expose every boundary left undefined.**

[Portfolio](https://thewoowon.com) · [GitHub](https://github.com/thewoowon)
