# Brand Building Plugin — v1.0.0

A skills-only portable Agent Plugins package for ChatGPT and Codex. English skill instructions, with output language matched to user requests. No external server, credentials, hooks or computer access required by the package itself.

## Usage
- Full project: invoke `brand-project` with the brief and constraints.
- Complete phase: invoke `brand-strategy`, `brand-development` or `brand-rollout`.
- Independent task: invoke the relevant specialist skill (e.g. `brand-positioning`, `brand-verbal-identity`, `brand-touchpoints`).
- Review: invoke `brand-review` with the artifact and gate (G1–G4).

Skills are instruction bundles, not autonomous background agents. Host-dependent skill discovery and tool access determine what can be executed. The plugin does not automatically persist project state, publish, produce print-ready artwork, or approve work. Use authorized tools and verify outputs. For a multi-skill workflow, use the coordinator; if direct skill invocation is unavailable, follow the specialist instructions where accessible.

## Skill inventory

| Skill | Purpose |
|---|---|
| `brand-project` | Coordinate a complete branding or rebranding project, choose phases, scope deliverables, track approvals and resume work. Use for full projects or ambiguous multi-stage branding requests. |
| `brand-strategy` | Lead the complete brand strategy phase: discovery, research, positioning and brand model; consolidate a strategy for approval. |
| `brand-discovery` | Discover and research a business, market, competitors, audience and existing brand; conduct stakeholder intake or brand audit. |
| `brand-positioning` | Define or evaluate brand positioning, target audience, market category, value proposition, differentiation and reasons to believe. |
| `brand-model` | Define the strategic brand model: purpose, mission, vision, values, promise, personality, essence and attributes. |
| `brand-development` | Lead the complete development phase, translating approved strategy into verbal and visual identity, systems, applications and handover. |
| `brand-creative-direction` | Translate strategy into a creative concept, creative territories, moodboard brief and art-direction principles. |
| `brand-verbal-identity` | Develop the brand’s name when in scope, story, narrative, voice, tone, language strategy, messaging, tagline, pitch and copy guidelines. |
| `brand-visual-identity` | Coordinate visual identity creation or review, from visual core elements through composition, look and feel, assets and design rules. |
| `brand-core-elements` | Design or specify the visual core elements of a brand: logo system, color, typography, graphics, imagery, patterns, iconography and motion when needed. |
| `brand-assets` | Organize, export and validate the reusable brand asset library, including logos, color libraries, typography references, graphics, imagery and motion assets. |
| `brand-composition` | Develop visual composition and recognizable brand look and feel: layout, grids, hierarchy, spacing, typography, color and imagery relationships. |
| `brand-design-system` | Build a reusable brand identity design system with visual and verbal rules, components, adaptation rules and quality checks. |
| `brand-touchpoints` | Map, prioritize and specify brand touchpoints across the customer journey and internal, digital, retail, product and marketing channels. |
| `brand-applications` | Design or review specific brand applications across approved touchpoints, including digital, print, packaging, social, corporate and environmental collateral. |
| `brand-master-artworks` | Convert approved applications into reusable editable master artworks, templates and production-ready exports for client use. |
| `brand-guidelines` | Write a practical brand guidelines manual covering strategy, verbal identity, visual rules, assets, design system and application examples. |
| `brand-handover` | Package and quality-check the final branding deliverables, assets, master artworks, guidelines, training and delivery acceptance. |
| `brand-rollout` | Lead the complete brand rollout phase, planning launch, preparing touchpoints, activating the brand and reviewing performance. |
| `brand-rollout-plan` | Plan brand launch or rebrand migration: objectives, audience, messaging, channels, timeline, resources, dependencies, risks and success metrics. |
| `brand-prelaunch` | Prepare a brand for launch: internal alignment, channel setup, content, production, quality control, scheduling and readiness review. |
| `brand-launch` | Coordinate launch-day activation, announcements, content publication, channel migration, customer communication and issue tracking. |
| `brand-postlaunch` | Evaluate brand launch performance, collect feedback, audit consistency, optimize touchpoints and establish ongoing brand governance. |
| `brand-review` | Review branding work at strategy, identity, delivery and launch approval gates, or independently audit a deliverable against defined acceptance criteria. |

## Packaging and validation

The ZIP contains `plugin.json` at its root, `skills/<name>/SKILL.md`, and bundled reference templates. Import using a host that supports portable Agent Plugins packages. For host-specific setup, see https://developers.openai.com/plugins/build/plugins and https://developers.openai.com/plugins/deploy/submission . No installation or runtime execution has been performed. Local structural validation checks manifests, skill metadata, references, and ZIP integrity. Runtime skill selection and behavior still need testing in the target host.

## Suggested smoke tests
1. Full project: ask for a new brand from a short business brief. Expect project scope, discovery and explicit assumptions rather than invented research or immediate final logo.
2. Standalone: ask for positioning using supplied facts. Expect a positioning framework, credible proof boundaries, and no unrelated identity work.
3. Design: request a complete visual system without providing design files. Expect transparent specifications or actual generated artifacts only when possible; no claims of editable master files that do not exist.
4. Gate: request launch approval with unresolved P1 blockers. Expect a fail/conditional recommendation and pending stakeholder decision, not automatic approval.
5. Rollout: request a launch plan with no verified channel access. Expect actionable plan, no claims of publication.
6. Rebrand: provide approved positioning and ask to revise packaging. Expect reuse of approved strategy, relevant touchpoint and technical checks only.
