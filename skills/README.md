# GhostLORD Web Quality Skills

A reusable Agent Skills collection for auditing, improving, and documenting web applications.

## Included skills

| Skill | Category | Purpose |
|---|---|---|
| [Accessibility Check](./accessibility-check/SKILL.md) | Design | Audit and improve web app accessibility across keyboard navigation, screen readers, semantic structure, focus behavior, forms, motion, and color contrast. |
| [Security Audit](./security-audit/SKILL.md) | Security | Find, prioritize, remediate, and verify application security vulnerabilities across code, dependencies, configuration, APIs, and deployment. |
| [Brand Consistency](./brand-consistency/SKILL.md) | Design | Extract a website's visual identity and apply consistent colors, typography, spacing, components, and tone across the product. |
| [Content & Documentation](./content-documentation/SKILL.md) | Design | Create clear, accurate product content and technical documentation with an AI co-author. |
| [Google Page Speed](./google-page-speed/SKILL.md) | Performance | Measure and improve Core Web Vitals, Lighthouse performance, loading behavior, and layout stability. |
| [Safe Migrations](./safe-migrations/SKILL.md) | Best Practices | Design and execute backward-compatible database schema and data migrations with rollback and integrity safeguards. |
| [Database Speed](./database-speed/SKILL.md) | Performance | Find and fix slow, expensive, or unstable database queries, indexes, and access patterns. |
| [Design Review](./design-review/SKILL.md) | Design | Audit a product interface for visual consistency, hierarchy, spacing, typography, polish, and usability. |
| [Email Templates](./email-templates/SKILL.md) | Features | Build responsive, accessible, brand-aligned transactional and lifecycle email templates and delivery-ready content. |
| [Code Quality Audit](./code-quality-audit/SKILL.md) | Best Practices | Perform a deep codebase audit for maintainability, architecture, correctness, reliability, and technical debt. |
| [Frontend Review](./frontend-review/SKILL.md) | Best Practices | Audit frontend implementation for component quality, state management, rendering performance, responsiveness, and browser best practices. |
| [Speed Optimization](./speed-optimization/SKILL.md) | Performance | Optimize application startup, runtime responsiveness, network use, caching, and bundle size. |
| [Privacy Audit](./privacy-audit/SKILL.md) | Security | Review personal-data collection, processing, retention, sharing, consent, and user rights against applicable privacy requirements. |
| [Professional Design](./professional-design/SKILL.md) | Design | Create distinctive, polished product interfaces with strong art direction, coherent systems, and production-ready interaction details. |
| [SEO Optimization](./seo-optimization/SKILL.md) | Features | Audit and improve technical SEO, on-page relevance, structured data, crawlability, and content quality. |

## Install / use

Each skill follows the Agent Skills folder convention and contains a `SKILL.md` with YAML frontmatter (`name`, `description`) and operational instructions.

Copy the desired skill folder into the skill directory supported by your agent or coding environment. Keep the folder name identical to the skill's `name` slug. Read the selected `SKILL.md` before starting the task.

## Skill authoring rules

- Keep instructions actionable, scoped, and tool-agnostic.
- Inspect the actual project before making claims.
- Separate confirmed findings from assumptions.
- Prefer measurable evidence and reproducible checks.
- Do not perform destructive, production, external-send, or intrusive security actions without explicit authorization.
- Never claim compliance, security, or performance outcomes beyond the tested scope.
- Report changes, tests, limitations, and residual risks.

## Categories

- **Design:** Accessibility Check, Brand Consistency, Design Review, Professional Design
- **Security:** Security Audit, Privacy Audit
- **Performance:** Google Page Speed, Database Speed, Speed Optimization
- **Best Practices:** Safe Migrations, Code Quality Audit, Frontend Review
- **Features:** Content & Documentation, Email Templates, SEO Optimization

## License

MIT (repository license).
