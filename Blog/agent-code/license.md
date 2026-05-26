---
author: lightb0x
date: 2026-05-26
---

Look out for license you’re granting to AI providers.
Especially if you’re a researcher.

# Prerequisite
I’m a researcher/engineer, and far from lawyer.

No matter what the interface is, your usage of AI comprises “contents”: which are “inputs” and “outputs”.

Most of the AI providers say that users own the contents.
However, the devil is in the details.

# Starter: xAI case
As of today (2026-05-26), the latest [xAI consumer terms of service (ToS)](https://x.ai/legal/terms-of-service) says:
> You grant, an irrevocable, perpetual, transferable, sublicensable, royalty-free, and worldwide right to xAI to use, copy, store, modify, distribute, reproduce, publish, display in public forums, list information regarding, make derivative works of, and aggregate your User Content and derivative works thereof for any purpose, including but not limited

This is quite radical, making me redo research on ToS focused on license.

[xAI enterprise ToS](https://x.ai/legal/terms-of-service-enterprise) says:
> Customer hereby grants to xAI a non-exclusive, worldwide, irrevocable, transferable (as set forth in Section 14.1), fully paid-up, royalty-free right and license to use, copy store, transmit, modify, and display the User Content in order to: (a) provide the Services to Customer; and (b) enforce xAI policies, to prevent abuse, and to perform operations relating to safety, compliance, and moderation.

While this seems safer, I’m being cautious because my use case is mainly coding for research (and the code may be patented).
Consider situation like this:
- xAI employee “copy store” contents “to perform operations relating to safety, compliance, and moderation” and defer the decision
- original contents are deleted after 30 days
- copy-stored contents are not deleted until further operations relating to safety, compliance, and moderation

This implies that, while you own your contents, xAI might retain those for their disposal.

I’m not sure on this because I’m not a lawyer,
but you can’t be too careful when it comes to safety.

I would not trust xAI API unless there are audits (routine and non-routine) from third party.

# For non-business: training use implication
As I know of, all of the business plans disable training use explicitly by default.
What are implications on “training use”?

Consider this situation:
- AI provider employee uses your content to train small model with high learning rate
- the newly trained model reproduces the content
- the content is now considered original and belongs to the provider

While you own your contents, the provider also owns your contents, either “as-is” or in a very similar manner.
The license you give to providers is irrevocable and permanent by allowing “training use”.

[Gemini web interface](https://gemini.google.com) enforces training use if you enable “my activity” and your plan is consumer-facing (AI (Plus|Pro|Ultra)).

# Patents: risk of provoking
For patents to be enrolled as new, it must not be a prior art.
It implies that the method should have not been provoked to public.
If it has been provoked, the patent may become unenforceable.

Usage of AI implies that the method is provoked to someone who does not have non-disclosure agreement (NDA).

Furthermore, if your plan does not support data processor addendum (DPA), the usage of AI can be hard to justify.

# Action items
- Review your ToS. AI models can do that for you.
- If you’re doing works on inventions and patents,
  - document your use of AI as much as possible (how much of the work is invented by you, vs. AI model?)
  - stick to plans that support DPA in the least
  - locally host the model if possible
- If your patent pending work might have been contaminated
  - thoroughly review your use of AI
  - pray, so that your AI provider remain silent
