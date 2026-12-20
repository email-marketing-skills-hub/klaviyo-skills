# Worked example: prevent duplicate cart and checkout emails

Synthetic store. Verified metrics for the example: Added to Cart, Started Checkout, Placed Order. Real integrations may yield different event names and properties.

| Profile | Timeline | Expected outcome |
| --- | --- | --- |
| A | Added to Cart; no checkout, opted into email | Consider cart email after the proposed delay |
| B | Added to Cart, then Started Checkout within delay | Cart message skipped; checkout flow takes precedence |
| C | Started Checkout, then Placed Order | No abandonment message |
| D | Started Checkout, no marketing consent | No marketing email or SMS |
| E | Started Checkout, email consent only | Email only, if otherwise eligible |
| F | Started Checkout, missing checkout link | Hold the message; don’t invent a link |

Start with one message in each eligible flow, define re-entry against the actual event IDs and verify exit rules again before each touch. Decide in advance whether to measure checkout completions in a holdout comparison or merely attributed revenue. Add unsubscribe and complaint guardrails. Nothing is activated in this example.
