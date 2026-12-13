# voicehue api key free: how do you get one, how much can you generate, and when do you have to pay? (OpenAI SDK and MCP setup included)

You can create **two free VoiceHue API keys per account**. The free plan gives the whole account **10,000 characters a month and 2,000 a day**, covers **standard voices only**, accepts **5,000 characters per request** (20,000 through a background job), and limits each key to **10 requests a minute**. The key is shown once, so copy it into a server-side environment variable before you close the dashboard.

This guide covers the exact signup path, the quota lines that decide whether the free key is enough, a working OpenAI SDK and curl setup, the MCP wiring for Claude Code, Codex and Cursor, and the error codes you will see when the free allowance runs out.

> **Quick recommendation:** Start on the free key if you only need standard voices and stay under 2,000 characters a day. If you need premium voices for a client demo, the **$5 starter top-up** is the lowest paid entry point VoiceHue advertises; a monthly **Pro** plan is listed at **$19.99**. Confirm the API character allowance on the plan card, because the web tool’s character counter is a different number.
>
> 👉 [Create a free VoiceHue API key](https://voicehue.com/login?mode=signup&next=%2Fdashboard%23api-keys&via=cash20)

## What the free VoiceHue API key includes

| Limit | Free plan | What it changes in practice |
| --- | --- | --- |
| Keys | 2 per account | You can separate a prototype from a demo, but both keys draw on the same account allowance. |
| Characters | 10,000/month; 2,000/day for the whole account | The daily cap bites first. A 2,500-character script will not fit in one day on the free plan. |
| Request size | 5,000 characters; 20,000 with a background job | Long articles need the job endpoint, not a bigger single request. |
| Rate | 10 requests/minute per key | Batch scripts need a queue or a sleep between calls. |
| Voices | Standard voices only | Premium voices use the daily premium trial, then paid premium characters. |
| Output | MP3 by default; WAV optional | A voice that cannot produce WAV returns `unsupported_format`. |
| Client | Server-side only | The API does not allow browser CORS requests. Do not put the key in front-end code. |

VoiceHue’s developer page says each of the two free keys comes with 10,000 characters a month. The OpenAPI description applies 10,000 a month and 2,000 a day to the whole account. Plan with the account-level figure. Two keys do not give you 20,000 characters a month, and the daily 2,000 cap is shared.

## Full plan comparison: free, starter top-up, and monthly tiers

VoiceHue sells the API through a free plan, one-off credit top-ups, and monthly plans. The exact API character allowance changes by tier. The table below lists the entry points and the numbers that are stable across the public docs; where the plan card carries the exact API figure, the link goes to the current plan page rather than a guessed checkout URL.

| Plan | API character allowance | Price and billing | Best for | Get it |
| --- | --- | --- | --- | --- |
| Free | 10,000/month; 2,000/day for the account | $0 | Prototypes, standard-voice output, low volume | [Create a free key](https://voicehue.com/login?mode=signup&next=%2Fdashboard%23api-keys&via=cash20) |
| $5 starter top-up | One-off credit pack; unlocks premium voices | $5 one-off, confirm on plan card | Testing premium voices without a subscription | [Check the starter option](https://voicehue.com/?via=cash20) |
| Pro | Larger monthly API allowance; exact figure on the plan card | $19.99/month, confirm on plan card | Solo developers shipping regularly | [Compare Pro](https://voicehue.com/?via=cash20) |
| Standard / Studio (higher tiers) | Higher monthly allowances; exact figures on the plan cards | Listed on the pricing page | Higher volume and team use | [See all plans](https://voicehue.com/?via=cash20) |

The web tool has its own daily character counter. It is not the API quota. If you are sizing an API integration, read the API character allowance on the plan card, not the number on the web tool’s paste box. VoiceHue also sells private Voice Studio voices; that is a separate paid workflow and does not increase the free API quota.

## How to get a free VoiceHue API key in three steps

1. Sign in with a verified email. Use the signup entry, then open the dashboard.
2. Go to **API keys** in the dashboard.
3. Create the key and copy it once. The full key is displayed only once. Store it in `VOICEHUE_API_KEY` on the server.

bash
export VOICEHUE_API_KEY="vh_live_..."


The API does not allow browser requests. A key placed in front-end JavaScript is exposed to anyone who opens developer tools. Keep it in a server environment variable, a secrets manager, or a local `.env` file that is not committed.

## The free quota, line by line

The free plan is **10,000 characters a month and 2,000 a day for the whole account**. The daily limit resets at 00:00 UTC. If you write a 1,800-character script, you have 200 characters left for the day. The monthly 10,000 figure is the second ceiling, not a separate pool.

Each key gets **10 requests a minute**. Two keys do not double the account characters, but they can help you separate workloads. A batch script that fires 20 short requests at once will hit `rate_limit_exceeded` on one key even when the character balance is fine.

A single request accepts **5,000 characters**. The background job route accepts **20,000 characters** and can return a signed callback. The JSON body is capped at 125 KB, so a 5,000-character input with a large pronunciation list can still fail. If the input is over the limit, the API returns `413 input_too_long` and includes the limit in the error body.

Free characters cover **standard voices**. Premium voices draw on the account’s daily premium trial, then on premium characters. A successful premium response includes `X-VoiceHue-Premium-Characters-Charged` and `X-VoiceHue-Premium-Trial-Characters`, so you can see whether the trial covered the request or whether it consumed paid characters.

VoiceHue does not publish a characters-to-audio-minutes conversion. Budget in characters. A 10,000-character month is a text budget, not a finished-audio runtime. Pronunciation replacements count too: the rewritten text is what gets billed.

The web app has a separate daily character counter. It can be larger or smaller than the API allowance depending on whether you are signed in, and it does not transfer to API calls. Do not use the web counter to estimate API headroom.

You can check the voice list without a key:

bash
curl -s "https://voicehue.com/v1/voices?language=en"


👉 [Read the official API limits and error codes](https://voicehue.com/developers?via=cash20)

## Run it in ten minutes: OpenAI SDK, curl, and MCP

The speech endpoint follows the OpenAI speech format. An existing OpenAI client needs two changes: the base URL and the key.

python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://voicehue.com/v1",
    api_key=os.environ["VOICEHUE_API_KEY"],
)

with client.audio.speech.with_streaming_response.create(
    model="voicehue-tts",
    voice="vh-zhixia",
    input="Hello from VoiceHue.",
    response_format="mp3",
) as response:
    response.stream_to_file("hello.mp3")


`model` is accepted for client compatibility and does not select the voice. Use the `voice` field for that. `speed` accepts 0.5 to 2. `response_format` accepts `mp3` (the default) or `wav`. Unknown fields are rejected with `invalid_request`, so typos do not pass silently.

The same request with curl:

bash
curl -s https://voicehue.com/v1/audio/speech \
  -H "Authorization: Bearer $VOICEHUE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"voicehue-tts","input":"Hello from VoiceHue.","voice":"vh-zhixia"}' \
  --output hello.mp3


For retries, send an `Idempotency-Key` header of up to 128 characters. A repeated key returns `409 duplicate_request` instead of charging the request twice. Every response carries `X-VoiceHue-Request-Id`; quote that ID when you contact support.

You can also pass up to 200 `pronunciations` pairs in the request body. Each side is limited to 100 characters. The longest term wins, Latin-script terms match whole words, Chinese, Japanese and Korean terms match anywhere, and the replacement is plain text, not IPA.

### MCP wiring for Claude Code, Codex and Cursor

VoiceHue runs a remote MCP server at `https://voicehue.com/mcp` over Streamable HTTP. A bare `initialize` call answers without a key, which is a cheap way to check that the endpoint is reachable:

bash
curl -s https://voicehue.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'


Tool calls need the key. The server exposes `text_to_speech` and `list_voices`, plus job tools such as `create_speech_job` and `get_speech_job` for longer text. Some clients also see transcription, dialogue and usage tools. MCP calls are capped at **3,000 characters per call**, use the same key and free quota as the HTTP API, and return the same error codes (`insufficient_quota`, `rate_limit_exceeded`, `invalid_api_key`).

Claude Code:

bash
claude mcp add --transport http voicehue https://voicehue.com/mcp \
  --header "Authorization: Bearer $VOICEHUE_API_KEY"


Codex CLI:

bash
codex mcp add voicehue --url https://voicehue.com/mcp \
  --bearer-token-env-var VOICEHUE_API_KEY


Cursor, in `~/.cursor/mcp.json`:

json
{
  "mcpServers": {
    "voicehue": {
      "url": "https://voicehue.com/mcp",
      "headers": { "Authorization": "Bearer ${env:VOICEHUE_API_KEY}" }
    }
  }
}


In ChatGPT on the web, enable developer mode under **Settings, Security and login**, then add the MCP URL with OAuth. That creates an API key named after the app, which you can revoke in the dashboard.

## What you will see when the free quota runs out

| Status | Code | Meaning | Fix |
| --- | --- | --- | --- |
| 401 | `invalid_api_key` | Missing, wrong, revoked or expired key; all four look identical | Recreate the key and check the environment variable. |
| 402 | `premium_trial_exhausted` | The daily premium trial is used up | Wait for 00:00 UTC or buy premium characters. |
| 402 | `insufficient_credits` | Not enough premium characters for this input | Shorten the input or top up. |
| 403 | `premium_not_allowed` | The key’s plan does not include premium voices | Use a standard voice or upgrade. |
| 413 | `input_too_long` | Input over the request limit | Split the text or use a job. |
| 429 | `insufficient_quota` | Key, account or shared network free quota exhausted | Check usage, wait, or upgrade. |
| 429 | `rate_limit_exceeded` | More than 10 requests a minute on one key, or too many attempts from one IP | Back off and retry. |
| 429 | `voice_daily_limit` | Daily cap for that voice reached | Read `resets_at` (00:00 UTC) and switch voice. |
| 429 | `premium_daily_cap` | Premium daily cap reached; monthly characters remain | Read `Retry-After`. |
| 503 | `capacity_exhausted` | Provider capacity for that voice is gone for the day | Retry later or switch voice. |

A 429 does not always mean your own quota is gone. VoiceHue also enforces a shared daily capacity, so a 429 can arrive while your dashboard still shows headroom. Branch on `code`, not on the message text. `409 duplicate_request` means your `Idempotency-Key` was reused.

👉 [Check current plans before you hit the quota wall](https://voicehue.com/?via=cash20)

## When a free key stops being enough

There are three triggers.

**You need premium voices.** Free characters cover standard voices. VoiceHue’s pricing summary says a purchase, including the $5 starter offer, unlocks premium voices for API use and shares the same character balance as the website. For a one-off premium demo, the $5 top-up is the cheaper experiment. For a production pipeline that uses premium voices every day, compare the monthly plans.

**Your input is over 5,000 characters.** Use the background job route for up to 20,000 characters. The job still counts against the same account quota, so a long article can consume the daily 2,000-character allowance in one call.

**Your volume or concurrency outgrows the free plan.** Ten requests a minute per key is fine for a chatbot that speaks one reply at a time. It is not fine for a batch renderer that processes 40 clips at once. Two keys do not double the account characters, so the paid plan is the real fix.

For a one-off premium voice test, the $5 starter top-up is the lower-risk purchase. For a regular production workload, compare the monthly plans by **API characters**, not by the web tool’s character counter. The plan card states the billing period and renewal terms; read it before checkout.

👉 [Compare the $5 starter and monthly plans](https://voicehue.com/?via=cash20)

## FAQ

**How many free API keys can I create?**
Two per signed-in account.

**What happens if I lose a key?**
The full key is shown once. Revoke it in the dashboard and create a new one. A missing, wrong, revoked or expired key all return the same `401 invalid_api_key`, so the error message will not tell you which case you are in.

**Can a free key use premium voices?**
Only within the account’s daily premium trial. After that, premium voices need premium characters from a purchase. The response headers show how many premium characters were charged and how many the trial covered.

**Which voices and languages are available?**
VoiceHue’s developer page lists 790+ voices in 40+ languages. The voice list changes, so query `GET /v1/voices?language=en` without a key or use `list_voices` through MCP instead of hard-coding a short list.

**Can I call the API from browser JavaScript?**
No. The API does not allow CORS requests. Keep the key on the server and proxy the audio through your backend.

## Which option fits your case

- Prototype, standard voices, under 2,000 characters a day: **free key**.
- Need premium voices for a single demo or client test: **$5 starter top-up**.
- Regular production with premium voices and more than 10,000 characters a month: **Pro monthly plan**.
- Higher volume or team use: compare the **Standard and Studio tiers** on the pricing page by their API character allowances.

Before you pay, confirm two things: the API character allowance on the plan card, and whether you actually need premium voices. If standard voices cover the project, the free key is not a trial that expires; it is a usable plan with a 2,000-character daily ceiling.

👉 [Start with the free VoiceHue API key, then upgrade only if you need premium voices](https://voicehue.com/login?mode=signup&next=%2Fdashboard%23api-keys&via=cash20)
