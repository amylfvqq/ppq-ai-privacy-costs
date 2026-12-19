# PPQ.AI Reddit: What Users Actually Say, Whether Your Chats Stay Private, and What Pay-Per-Use Really Costs

If you searched "ppq.ai reddit," you're probably trying to answer one question before putting money in: is this pay-per-prompt AI gateway real, or too obscure to trust? Here's the honest state of things as of December 2026. Reddit coverage of PPQ.AI is thin, and almost all of it dates to late 2024 and early 2025, when the founder himself posted the product to two subreddits. What exists is mildly positive with some real complaints, nothing that reads like a scam report, and nothing recent enough to lean on by itself. So this piece does two things: it reconstructs every substantive Reddit comment that's actually out there, including the awkward ones, and then fills the gap with what Reddit never covered, namely how the privacy claim works and where it stops, and what pay-per-use costs in practice.

PPQ.AI (PayPerQ) is a private, pay-per-message gateway to chat models like Claude, GPT, Gemini and Grok, plus image and video generation and an OpenAI-compatible API. There's no subscription at all. You top up a balance starting at $0.10 and pay per message, at each model's own token rate.

> **Short version:** based on everything verifiable, PPQ.AI looks legitimate: the founder engages publicly under his own name, the enclave code is open source, and independent price trackers list it alongside established marketplaces. It fits people who'd rather spend around $4 a month spread across many models than $20+ per subscription, and crypto users who don't want a card attached. It's a poor fit if you need guaranteed uptime on one specific model or want *private* image and video generation. 👉 [Top up $0.10 and try the free model before committing anything](https://ppq.ai/invite/febae3ed)

## The three ways to use it, and what each costs

PPQ.AI has no plan tiers to compare, which surprises people arriving from a subscription mindset. You're choosing between usage modes, not packages:

| Mode | What you get | What it costs | Start here |
| --- | --- | --- | --- |
| Free model chat | Pick "Free Model" in the model menu | $0, no balance needed | [Open the free model](https://ppq.ai/invite/febae3ed) |
| Pay-per-message chat | Claude, GPT, Gemini, Grok and more in one interface; switch models mid-conversation | Per-message token pricing, from a balance you top up at $0.10 minimum | [Start chatting pay-per-message](https://ppq.ai/invite/febae3ed) |
| API for coding tools | OpenAI-compatible endpoint at `api.ppq.ai/v1`, plus a native Anthropic endpoint for Claude Code; works in Cursor, Cline and similar tools | Same per-token billing; no account-level rate limits from PPQ.AI | [Get an API key](https://ppq.ai/invite/febae3ed) |

Every mode runs off the same balance. The free model is genuinely free; everything else is billed at the model's own rate, and prices can differ a lot between models, which the next sections get into.

## What Reddit actually says about PPQ.AI

There are two threads worth reading, both started by the founder, Matt Ahlborg, plus a handful of comments underneath them.

The first, on r/ClaudeAI in December 2024, went nowhere. The most-upvoted reply, at exactly one point, was "This makes zero sense." Nobody explained the concept well enough to change that, and one of the few other comments, from a user who liked "the ability to try many diff models without having to commit to a subscription," sat at zero points. If your impression is that PPQ.AI has no Reddit presence, this thread is why.

The second, on r/Bitcoin in January 2025, is where the substance is. Ahlborg introduced PPQ.AI as his "life's work for the last year," laid out the use cases (premium AI without full subscriptions, one place for all models instead of being locked into one company's ecosystem, and access for global users who can't connect a Visa or Mastercard), and answered questions directly. A few things from that thread matter for a purchase decision today:

**The actual user feedback was thin but positive.** One commenter wrote, "I use PPQ quite often and i surely raccomand it to you all," with the caveat that they wanted internet access on more models than just Perplexity at the time. Another tested it live: "tried a couple of sonnet queries and they worked great," though their DeepSeek R1 query "is just kind of hanging and not answering." Ahlborg's response was that DeepSeek was in high demand. That's a real data point on reliability: during demand spikes, a specific model can stall.

**The founder was candid about the product's obscurity.** Asked why the service hadn't gained attention, he said the Bitcoin subreddit mods approved the post "in the dead of night," that traction existed "just not with the reddit crowd," and declined to share user numbers, offering only a "respectable and growing user base." He also confirmed at the time that the company had two full-time employees and had been operating for nearly a year. In June 2025 the company announced a $500K funding round led by Iniitial Capital and Fulgur Ventures, though coverage of that announcement is limited to press releases rather than independent reporting.

**Tor works, with a workaround.** Ahlborg confirmed the service "Works via TOR," and pointed to a bookmark feature that solves a genuine annoyance: privacy browsers that wipe your credit ID from storage on exit.

**On the OpenRouter question.** A commenter brought it up, and Ahlborg's answer is the only comparison on record: "We aren't too much different from openrouter except I think openrouter caters more to B2B," adding that PPQ.AI charges a margin on top of what it pays providers and that he considers its interface more advanced. Independent price aggregators now track ppq.ai in the same feeds as OpenRouter, which at least confirms it operates as a live, priced marketplace rather than a vaporware landing page.

The main limitation of all this: it's roughly two years old, and nobody has posted a substantive recent review. Treat the Reddit record as historical evidence that the service worked and the founder engages honestly, not as current user sentiment.

## The privacy claim, and the three places it stops

The privacy pitch is the most specific thing about PPQ.AI, and it's verifiable in a way most "private AI" claims aren't. Text chats from the web app and the API are decrypted inside an AWS Nitro Enclave, an isolated machine that neither PayPerQ staff nor AWS can log into; the TLS connection from your device terminates inside it. The enclave's code is open source on GitHub and built reproducibly, and before sending anything, the web app fetches the enclave's AWS-signed attestation and compares its code fingerprint against the published build. If verification fails, the app stops the request rather than sending your message through an unverified route. If you want to check on your own machine, set `PPQ_API_KEY` and run `npx ppq-private-mode`, then point OpenAI SDKs at `http://127.0.0.1:8787/v1` or Claude Code at `http://127.0.0.1:8787`.

The company also documents what the enclave does *not* cover, in three places, and these are the boundaries Reddit threads never spelled out:

1. **On most models, the AI provider still reads your prompt.** That's where the model runs. The provider sees it without your identity attached, but it sees it. The exception is E2EE models, which run on confidential-computing GPUs so even the provider can't read the prompt.
2. **Images, video and audio don't go through the enclave yet.** If your use case is private image generation, the strong privacy guarantee doesn't apply to it.
3. **Your IP address is visible at the network edge and stored with your request records,** as on any website. If that matters, the Tor support and the bookmark workaround are relevant.

Account storage follows the same choose-your-level logic. No account is required; PayPerQ only needs a credit ID, which works like cash: whoever holds it can spend the balance, and it can't be recovered if you lose it (you can add a passkey or an email, Google or GitHub login as a recovery path). With no account, chats live only in your browser. With a passkey, they're encrypted with AES-256-GCM before syncing, so PayPerQ stores only ciphertext. With an email/Google/GitHub login, a synced copy sits on PayPerQ's servers without end-to-end encryption. Through the API, PayPerQ keeps no conversation content.

One identity detail worth knowing before you pay: paying by card ties that card to your credit ID at the PayPerQ layer, though never at the model provider. If that bothers you, Bitcoin, Lightning or Monero don't create that link. 👉 [Open a balance with crypto and keep the card out of it](https://ppq.ai/invite/febae3ed)

## What pay-per-use actually costs

The company's own numbers: minimum top-up is **$0.10**, the average chat user spends about **$4 a month**, and per the founder's January 2025 post the average query costs around **$0.02**, with users trying models from about three different AI companies. Those are company-reported figures, not audited, but the pricing structure behind them is public and checkable.

Per-token rates vary enormously by model. A few examples from the current pricing page, listed per million tokens:

| Model | Input | Output |
| --- | --- | --- |
| Claude Sonnet 5.5 | $2.11 | $10.55 |
| GPT-6.2 Sol Pro | $2.11 | $10.55 |
| DeepSeek Flash Latest | $0.0274 | $0.274 |
| Solar Mini 4.5 | $0.0106 | $0.0422 |

Each model also shows a second, higher rate tier on the page, and some models come in a separate TEE variant (the confidential-computing versions behind the E2EE claim) priced distinctly; DeepSeek Flash Latest, for instance, lists at $0.3165 per million input tokens in its TEE version versus $0.0274 for the standard one. The practical takeaway: the strongest privacy option costs meaningfully more, so decide per task whether you need it. Since rates change with the underlying providers, treat the pricing page as the source of truth before you top up. 👉 [Check the live per-token price list](https://ppq.ai/invite/febae3ed)

On whether the margin is exploitative: an independent aggregator tracking marketplaces hourly lists Solar Mini 4.5 at about $0.010 per million input tokens at the cheapest competing marketplace, against ppq.ai's $0.01055. On at least some models, the markup is small. On others it may not be, which is exactly why the per-model comparison matters before heavy use.

Two cost-adjacent notes. First, Lightning payments carried a 5% bonus as of the January 2025 post; that was eighteen months before this writing, so confirm it's still active on the site rather than assuming. Second, PPQ.AI imposes no account-level rate limits, but the underlying models can still return HTTP 429 errors, which matters if you're pushing an agent through the API all day.

## Who PPQ.AI suits, and who should skip it

PPQ.AI makes sense for a specific reader: someone paying for one or two $20/month AI subscriptions but mostly using a fraction of each, who'd rather pay $4-ish a month spread across Claude, GPT, Gemini and whatever else; a crypto holder who wants to pay without linking a card; a privacy-conscious user doing mostly *text* work who can live with the provider seeing prompts unattributed; and a developer running Claude Code or Cursor who wants to pick a cheaper model per task instead of one premium subscription. The free model plus a $0.10 minimum top-up means the trial cost is trivial.

Skip it if any of these describe you: you need guaranteed availability of one specific model (the DeepSeek stall in the Reddit thread shows what a demand spike looks like, and there's no SLA); your main use is image or video generation and you want those covered by the enclave (they aren't); or you want consumer protections like a documented refund policy. PayPerQ doesn't prominently publish refund terms, and the credit ID is deliberately designed like cash, which cuts both ways: nothing to leak, nothing to recover. Add a passkey or email login on day one, or a browser wipe takes your balance with it.

## The decision, in three lines

- Want to sample many models without subscriptions, comfortable paying in crypto or with a small card top-up → start with the free model, then a $0.10 balance.
- Care about privacy more than convenience → use text models, prefer TEE/E2EE variants where offered, pay in Bitcoin/Lightning/Monero, and skip the email login in favor of a passkey.
- Need one model running reliably at volume, or private image/video work → this isn't the right tool for that part of your workflow.

Before you top up, do two things: scan the live pricing page for the models you'll actually use, and add a recovery method to your credit ID. 👉 [Create your credit ID and start with $0.10](https://ppq.ai/invite/febae3ed)
