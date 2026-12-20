# Klaviyo Skills – Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Klaviyo Skills cover: 12 ecommerce email and SMS skills](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 Klaviyo skills for ecommerce flows, audiences, consent, email and SMS, signup forms, campaign testing, reporting, deliverability, and read-only API planning. Work from a brief, anonymized store events or aggregate reports. The pack does not connect a Klaviyo account, send email or SMS, or change live flows.

## Install

```bash
git clone https://github.com/email-marketing-skills-hub/klaviyo-skills.git
claude --plugin-dir ./klaviyo-skills
```

Try `/klaviyo-skills:klaviyo-shopify-commerce-flows`. For other [Agent Skills](https://agentskills.io/specification) hosts, install the complete skill folders under `skills/` using the host's instructions.

## Try it

> Review these redacted Shopify events and plan abandoned cart and checkout flows without double-sending. Define purchase exits, consent per channel, timing, and six synthetic QA profiles. Keep everything as a draft.

See the [worked Shopify flow example](examples/shopify-flow-review.md).

## Skills

| Skill | Best for |
| --- | --- |
| [Account audit](skills/klaviyo-account-audit/SKILL.md) | Audit a Klaviyo account using sanitized settings and aggregate reports; prioritize flow, consent, deliverability, and reporting fixes. |
| [Profiles and consent](skills/klaviyo-profiles-and-consent/SKILL.md) | Plan Klaviyo profile imports and list migrations with consent provenance, suppression, identity matching, and permission checks. |
| [Segments and lists](skills/klaviyo-segments-and-lists/SKILL.md) | Design Klaviyo segments and lists using profile properties, event metrics, consent and time windows; verify the rule logic. |
| [Campaign drafts](skills/klaviyo-campaign-drafts/SKILL.md) | Draft a Klaviyo email campaign or newsletter with copy, targeting, exclusions, dynamic fallback and pre-send QA. |
| [Flow architecture](skills/klaviyo-flow-architecture/SKILL.md) | Plan Klaviyo welcome, win-back, onboarding, and post-purchase flows with triggers, splits, profile filters, re-entry and timing. |
| [Shopify and ecommerce flows](skills/klaviyo-shopify-commerce-flows/SKILL.md) | Plan Shopify-connected Klaviyo browse, cart, checkout, post-purchase, and replenishment flows with real event distinctions and exits. |
| [Email and SMS coordination](skills/klaviyo-email-and-sms-coordination/SKILL.md) | Plan coordinated Klaviyo email and SMS touches without treating channel permissions or frequency controls as interchangeable. |
| [Signup forms](skills/klaviyo-signup-forms/SKILL.md) | Plan a Klaviyo popup, embedded signup form, or multistep signup with permission, targeting, and measurement QA. |
| [A/B testing](skills/klaviyo-ab-testing/SKILL.md) | Design and interpret Klaviyo campaign, flow, or form tests with a clear hypothesis and decision rule. |
| [Reporting and attribution](skills/klaviyo-reporting-and-attribution/SKILL.md) | Read aggregate Klaviyo campaign and flow reports and distinguish conversion metrics, attributed revenue, and incremental lift. |
| [Deliverability](skills/klaviyo-deliverability/SKILL.md) | Diagnose changes in Klaviyo email delivery and engagement using redacted reports, branded sending-domain status, suppression and complaint signals. |
| [Read-only API planning](skills/klaviyo-api-readonly/SKILL.md) | Design or review authorized read-only Klaviyo data access using current API revisions, minimal scopes, cursor pagination and rate limits. |

Independent skills pack. Not an official Klaviyo product. Verify current plan and event availability, and never paste credentials or unredacted subscriber exports into a prompt.
