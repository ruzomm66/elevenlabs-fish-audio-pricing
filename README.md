# ElevenLabs vs Fish Audio: Which Is Cheaper, Which Plan Do You Need, and Where Does the Price Gap Disappear?

ElevenLabs starts at $6/month for 30,000 credits (about 30 minutes of speech) with a commercial license, while Fish Audio's first paid plan is $15/month for up to 200 minutes. Fish Audio wins on cost per minute by roughly three to one, but the "4 to 11 times cheaper" claim you'll see in older comparisons no longer holds against ElevenLabs' current API prices. What actually decides this comparison is billing units, plan structure, and whether you need anything beyond raw text to speech.

Below: every ElevenLabs plan with current prices, the real multiplier between the two APIs, the limits that only show up in the docs, and a clear rule for which one to buy.

## Quick pick

Most readers should buy ElevenLabs: **Starter at $6/month** if you want to test commercial use cheaply, **Creator at $22/month** if you need a professional voice clone slot. Fish Audio makes more sense if you're generating large volumes of English narration or want an open model you can run yourself.

When not to pick ElevenLabs: if your only requirement is the lowest per-character price on plain English at high volume, Fish Audio's API is cheaper, and no ElevenLabs plan changes that.

👉 [See all ElevenLabs plans and today's prices](https://try.elevenlabs.io/trytts)

## All ElevenLabs plans side by side

| Plan | Price per month (annual) | Credits and audio | Best for | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | 10,000 credits, non-commercial only | Testing voices before paying | [Start on the free tier](https://try.elevenlabs.io/trytts) |
| Starter | $6 ($5 annual, $60/year) | 30,000 credits, ~30 min, instant cloning, commercial license | First paid project | [Open Starter](https://try.elevenlabs.io/trytts) |
| Creator | $22 (~$18.33 annual) | 121,000 credits, ~121 min, 1 professional clone slot | Creators who need a cloned voice | [Open Creator](https://try.elevenlabs.io/trytts) |
| Pro | $99 | 600,000 credits, ~600 min | Regular production work | [Open Pro](https://try.elevenlabs.io/trytts) |
| Scale | $299 | 1,800,000 credits, 3 seats | Small teams sharing a balance | [Open Scale](https://try.elevenlabs.io/trytts) |
| Business | $990 | 6,000,000 credits, 10 seats | Larger teams and heavier volume | [Open Business](https://try.elevenlabs.io/trytts) |

All prices are in USD, billed monthly unless noted, and were checked against ElevenLabs' pricing page and third-party reviews published between October and November 2026. Confirm on the live page before you buy, since plan details change.

A few things the table doesn't show. Every plan from Starter up includes 20 Basic seats plus one Full seat; Scale and Business add shared Full seats. Unused credits roll over for up to two months on paid plans, which matters if your output is lumpy rather than steady. Per-minute cost drops as you go up: $0.20 on Starter, $0.18 on Creator, $0.17 on Pro, based on ElevenLabs' own estimate of about 1,000 characters per minute.

On the API side, ElevenLabs charges $0.08 per 1,000 characters for Eleven v4, v3 and Multilingual v2, and $0.04 per 1,000 for v4 Turbo, v3 Conversational and Flash v2.5. That's $80 and $40 per million characters respectively.

## What Fish Audio charges, and why the multiplier changed

Fish Audio's plan structure, for reference:

| Plan | Price per month | Included speech | Clone slots |
| --- | --- | --- | --- |
| Free | $0 | 8,000 credits, up to 7 min, 500 characters per generation | None |
| Plus | $15 ($11 annual, $132/year) | 250,000 credits, up to 200 min | 1 professional |
| Pro | $100 ($75 annual) | 2,000,000 credits, up to 1,620 min | 5 professional, 3 seats |
| Max | Price not published in the sources reviewed | 6,250 min | 15 professional |

Fish Audio publishes no monthly fee for Max, so treat that row as a feature list and check the current page before budgeting. Its plans do not roll over: unused credits expire each billing cycle.

The API is where the comparison gets interesting. Fish Audio's production model, S2.1 Pro, costs $15 per million UTF-8 bytes with no monthly minimum. Drama 3 costs $50 per million bytes. Against ElevenLabs' $40 per million characters for Turbo/Flash and $80 for v4, on English text that works out to:

- About **2.7x cheaper** than ElevenLabs' Turbo and Flash models
- About **5.3x cheaper** than Eleven v4

The widely repeated "4 to 11 times cheaper" figure comes from older ElevenLabs pricing, before its API rates came down. Anyone quoting it today is working from stale numbers.

## The billing unit is where the advantage shrinks

ElevenLabs counts characters. Fish Audio counts UTF-8 bytes. In English, one letter is one byte, so the two units line up and the multipliers above hold.

In other scripts they don't. An Arabic character typically takes 2 bytes in UTF-8, and most Chinese or Japanese characters take 3. A million Japanese characters is roughly 3 million bytes, which turns a $15 Fish Audio bill into about $45. That's above ElevenLabs' $40 per million characters for v4 Turbo, and close to v4's $80 once you're working with dense text.

If your content is English or another Latin-script language, Fish Audio's API price advantage is real and substantial. If you're producing Hindi, Arabic, Chinese, Japanese or Korean at volume, price both against your actual script before assuming Fish Audio is cheaper. In some of those cases, ElevenLabs' per-character billing is the better deal, which is the opposite of what most comparison posts tell you.

### Cost per hour of audio, with the caveats

Two estimates circulate, and they disagree because they assume different character counts per hour.

A third-party analysis using 54,000 characters per hour puts Fish Audio's S2.1 Pro at roughly $0.81 per audio hour, ElevenLabs v4 at about $4.32, and Turbo/Flash at about $2.16. Fish Audio's own documentation says 1 million bytes is roughly 180,000 English words, or about 12 hours of speech. That implies roughly 83,000 bytes per hour, or about $1.25 per audio hour.

Both are estimates built on assumptions about speaking rate. Use them to gauge the order of magnitude, not to forecast an invoice. The reliable number is the per-unit price, because that's what you're actually billed.

## Feature and limit comparison

|  | ElevenLabs | Fish Audio |
| --- | --- | --- |
| Languages | 90+ on Eleven v4 and v4 Turbo; 70+ on v3 | 83 in S2.1 Pro docs; 30+ on the home page; 13 for zero-shot cloning |
| Voice library | 10,000+ | 2,000,000+, mostly community uploads |
| Instant cloning | ~10 seconds of audio, from Starter | ~10 seconds, free tier included |
| Professional cloning | ~30 min of audio plus a verification phrase read by the voice owner, from Creator (1 slot; 3 on Scale, 10 on Business) | At least 10 min of audio, web app only, from Plus (1 slot; 5 on Pro, 15 on Max) |
| Time to first audio | ~100ms median on v4 Turbo and Flash v2.5, per ElevenLabs | 100ms on s2-pro, per Fish Audio |
| Output formats | Includes mu-law and A-law at 8kHz | mp3, wav, pcm, opus only |
| API concurrency | Plan-based | Starts at 5 requests; rises to 15 at $100 spend, 50 at $1,000 |
| Self-hosting | Private VPC on AWS SageMaker and GCP Vertex AI | VPC, on-prem, air-gapped; $10,000 setup plus $10,000/month minimum, 12-month commitment |
| Compliance | SOC 2 Type 2, ISO 27001, PCI DSS Level 1, HIPAA with BAA on Enterprise, GDPR; data residency in US, EU, India, Singapore | SOC 2 audit in progress, available under NDA when complete; HIPAA-aligned configuration and BAA available |

Three of these rows deserve more than a table cell.

**Output formats.** Fish Audio doesn't produce mu-law. If you're connecting to a US phone line through Twilio or a similar carrier, which expects 8kHz mu-law, you'll need a transcoding step. ElevenLabs supports mu-law and a-law at 8kHz directly. For anyone building voice agents that take real phone calls, that's an engineering task you either do or avoid.

**Language count.** Fish Audio's own pages disagree with each other: 83 in the model documentation, 30+ on the homepage, 13 on the cloning page. Check that your target language is actually supported before committing to a plan, and test it in the free tier.

**Self-hosting.** Fish Audio's open weights are governed by the Fish Audio Community License, which allows commercial use below $500,000 in annual revenue and prohibits offering the model as a hosted service at any revenue level. Above that threshold you need written permission. ElevenLabs offers private VPC deployment on AWS and GCP instead of open weights.

## What the quality evidence actually says

Two independent blind tests get cited, and they point in different directions for explainable reasons.

The Artificial Analysis Speech Arena, checked in November 2026, ranked Eleven v4 and v4 Turbo in the top two positions by blind listening votes. Fish Audio's highest-ranked model, Drama 3, placed seventh. That's the strongest current third-party signal, and it favors ElevenLabs.

Design Arena's Audio Realism Bench from 4 August 2026 ranked ElevenLabs' Eleven v3 12th of 13 models with a score of 938, while a competitor's model took first place. Fish Audio didn't participate. Both Eleven v4 and Fish Audio's Drama 3 launched after that test ran, so the result describes a model generation that's already been superseded on both sides. Treat it as history, not a current verdict.

The two results don't conflict once you check the dates and versions: one tested current models, the other tested models that have since been replaced. Neither justifies a blanket claim that one platform sounds better. Run the same paragraph through both free tiers and listen yourself; both give you enough free credits to do that in ten minutes.

## Free tiers and commercial rights

ElevenLabs Free gives you 10,000 credits a month for non-commercial use only. Published output must carry "elevenlabs.io" or "11.ai" in the title, and music made with Eleven Music must be credited as "Eleven Music." Every paid plan includes a commercial license, with Beta Services excluded.

Fish Audio Free gives 8,000 credits, about 7 minutes of speech, capped at 500 characters per generation, for personal non-commercial use. Anything you publish from it must credit Fish Audio in the title or description.

The commercial terms on Fish Audio's paid plans carry a restriction worth reading twice: the plan FAQ licenses "verified voices (that you own)" for commercial use. If you plan to use a voice from the 2 million-entry community library in paid work, confirm with Fish Audio that your use is covered. ElevenLabs' paid plans grant commercial use of generated audio more broadly, which matters if you're producing client work.

If you need a commercial license and want the cheapest entry point, Starter at $6/month is the lowest-cost way to get one on either platform.

👉 [Get the $6 Starter plan with commercial rights](https://try.elevenlabs.io/trytts)

## When Fish Audio is the better buy

Being straight about this: Fish Audio wins in three specific situations.

**High-volume English or European-language speech-to-text-to-audio pipelines.** At $15 per million bytes with no subscription, the API undercuts ElevenLabs by 2.7x to 5.3x on Latin-script text. If you're generating thousands of hours of English narration and don't need dubbing, sound effects or agents, that gap is real money.

**Teams of three or more on a budget.** Fish Audio Pro costs $100/month and includes 3 seats and 5 professional clone slots. ElevenLabs' first plan with shared seats is Scale at $299, and its clone slots only reach 5 total on Business at $990. A three-person studio needing multiple cloned voices will find Fish Audio substantially cheaper.

**Open weights and self-hosting under $500,000 revenue.** If you need to run the model on your own infrastructure and you're under the license threshold, Fish Audio publishes the weights. ElevenLabs' equivalent is a private VPC deployment, which is an enterprise arrangement rather than a download.

Everything else points to ElevenLabs: dubbing into 90+ languages, sound effects, music, voice isolation, the ElevenAgents stack with Twilio and SIP telephony, workflow testing, the completed SOC 2 Type 2 audit, and data residency options. Fish Audio's agents API is a developer primitive; ElevenLabs' is a product.

## FAQ

**Is Fish Audio actually cheaper than ElevenLabs?**
Yes for plain English text, by about 2.7x against ElevenLabs' Turbo and Flash models and about 5.3x against Eleven v4. The advantage narrows or reverses for scripts that take 2–3 bytes per character, such as Arabic, Chinese and Japanese.

**Can I use the free tiers commercially?**
No. ElevenLabs Free is non-commercial and requires attribution in published titles. Fish Audio Free is personal non-commercial only, capped at 500 characters per generation, and requires crediting Fish Audio.

**Does the Fish Audio API have a minimum spend?**
No. It's pay-as-you-go at $15 per million UTF-8 bytes for S2.1 Pro with no monthly minimum, and API usage is billed separately from plan credits.

**Can I self-host either one?**
Fish Audio publishes weights under a license that permits commercial use below $500,000 annual revenue and forbids offering the model as a hosted service. ElevenLabs doesn't offer weights but does offer private VPC deployment on AWS SageMaker and GCP Vertex AI.

**How many minutes do I actually need?**
Estimate from your script length rather than guessing: at roughly 1,000 characters per minute, a 10-minute video needs about 10,000 characters, so ten such videos a month is 100,000 characters. That fits ElevenLabs Creator (121,000 credits) or Fish Audio Plus (200 minutes) comfortably. Add 20–30% for retakes you'll discard.

**Do unused credits expire?**
On ElevenLabs paid plans they roll over for up to two months. Fish Audio credits reset each billing cycle with no rollover.

## How to decide

Use this rule. If you need dubbing, sound effects, music, voice agents with real phone numbers, a completed SOC 2 Type 2 audit, or the strongest current blind-test rankings, buy ElevenLabs, and start at Starter if you're testing or Creator if you need a professional clone. If you're pushing large volumes of English or European-language audio through an API and nothing else on the feature list matters, Fish Audio's per-byte rate is lower and its $100 plan covers three seats.

Two things to verify before you enter a card number. First, open the live pricing page, because every figure here reflects pages read between October and November 2026 and plan details change. Second, read the commercial terms for the specific voices you intend to use, particularly on Fish Audio's community library, where the paid license covers voices you own rather than every voice in the catalog.

👉 [Check ElevenLabs' current plans and start with the $6 tier](https://try.elevenlabs.io/trytts)
