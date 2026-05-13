# AI Compute Cost & Sovereignty Calculator

A first-principles, transparent calculator for sizing AI infrastructure under real-world constraints. Answers two questions:

1. **How much compute do I actually need for my use case?**
2. **How should I structure it** — local-only, all-cloud, hybrid, or edge+central — given my cost, sovereignty, and policy constraints?

Built as a single HTML file. No build step, no dependencies, no server. Open it in a browser.

## Use it

- **Live:** [open `compute-calculator.html`](compute-calculator.html) in any modern browser, or host it on GitHub Pages / Netlify / S3.
- **Locally:** double-click the file. Everything runs client-side.
- **Share a scenario:** every slider change updates the URL — copy the address bar to share your exact scenario.

## What it does

- **4 presets** (National AI Service, Enterprise Inference Platform, Research/Training Cluster, Custom) seed all inputs with sensible defaults.
- **Workload-first sizing.** You describe users, queries, model, latency — the tool computes the GPU fleet required (inference + optional training, using the 2× and 6× FLOPs approximations from Kaplan et al.).
- **Four architectures priced side-by-side:** Local-only, All-cloud, Hybrid (sensitive workloads local + burst), Edge+Central (distributed inference + central training).
- **Sovereignty as badges, not dollars.** A 10-dimension matrix (data residency, vendor lock-in, time-to-operational, capex burden, exit cost, geopolitical resilience, etc.) shows where each architecture is strong/weak — qualitatively. No fake-precise "sovereignty premium" in dollars.
- **Sensitivity analysis.** Identifies the 3 inputs that, perturbed ±25%, most change the recommended architecture. Tells you which assumptions actually matter.
- **Time-horizon view.** TCO at 3, 5, 7, 10 years so you can see the crossover point.
- **NPV** with a user-set discount rate.
- **Auditable.** Every formula is in the Methodology section. Every default has a dated source link. Every badge rule is a deterministic function in `BADGE_RULES` — view source.

## What it isn't

This is a model, not a forecast. Use it to bound the conversation and identify which assumptions matter — not to pick a vendor. Pricing especially moves fast; all defaults are point-in-time estimates.

## Explicitly out of scope in v1

Carbon / Scope 2 emissions, multi-currency, hyperscaler-specific negotiated rates, MoE efficiency, backup/DR, compliance-certification cost, real-time pricing APIs, user accounts.

## Stack

- Vanilla JS, single HTML file, no dependencies
- URL params for shareable state
- `window.print()` + print stylesheet for PDF export
- ~1300 lines total, fully readable

## License

[MIT](LICENSE) © 2026 Brown Lab LLC. Free to use, modify, and distribute with attribution.

## Credits

Brown Lab LLC · Visual/interaction model inspired by [McCalip's space-datacenter calculator](https://mccalip.com/) · Cloud-vs-local + financing framing from GTS2025 simulators.
