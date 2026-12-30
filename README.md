![Awesome Free AI API — verified free tiers](assets/banner.png)

# Awesome Free AI API

Every **free AI API** and **free LLM API** tier in one verified dataset: permanent free tiers, trial credits, and providers whose free API is gone. Each entry shows the published limits, the catch, a link to the provider's own source, and the day it was last checked.

[![Providers](https://img.shields.io/badge/providers-19-black?style=flat-square)](data.json) [![Active free](https://img.shields.io/badge/active%20free-9-brightgreen?style=flat-square)](#free-ai-api-tiers-that-are-actually-free) [![Verified](https://img.shields.io/badge/verified-2026--12--30-blue?style=flat-square)](CHANGELOG.md) [![License: CC0](https://img.shields.io/badge/license-CC0-lightgrey?style=flat-square)](LICENSE) [![Telegram](https://img.shields.io/badge/telegram-%40aiclub__id-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/aiclub_id)

**[Website](https://yanstd888.github.io/free-ai-api/)** | [JSON data](data.json) | [CSV data](data.csv) | [Changelog](CHANGELOG.md) | [Weekly updates on Telegram](https://t.me/aiclub_id)

## The receipt

```
AWESOME FREE AI API                       2026-12-30
----------------------------------------------------
  9  Active free tiers                     $0.00
  3  Trial credits (they end)              $0.00
  7  No free tier / retired                $0.00
----------------------------------------------------
 19  providers, each with a primary source
TOTAL                                          $0.00
```

**Jump to:** [Quick picks](#quick-picks) · [How every entry is checked](#how-every-entry-is-checked) · [Actually free](#free-ai-api-tiers-that-are-actually-free) · [Trial credits](#trial-credits-not-permanent-free-tiers) · [No longer free](#no-free-api-tier-anymore) · [No credit card](#free-llm-api-with-no-credit-card) · [No signup](#free-ai-api-with-no-signup) · [OpenAI-compatible](#openai-compatible-free-apis) · [Indonesia](#free-ai-api-for-indonesia-qris-and-rupiah-payment) · [Provider details](#provider-details-and-primary-sources) · [FAQ](#faq)

> **Disclosure:** This repository is maintained by Yan ([@yanstd888](https://github.com/yanstd888)), owner of [SUPERTOKEN](https://supertoken.id) and the [AICLUB Telegram channel](https://t.me/aiclub_id). SUPERTOKEN appears below under the same rules and evidence standard as every other provider; it is not ranked first and its limits are not embellished. All links are clean official URLs — no affiliate or referral links.

## Quick picks

Verified picks for the most common jobs. Full limits and sources are in the tables and provider details below.

| If you need | Start with | Why |
| --- | --- | --- |
| A permanent free LLM API | [Google Gemini AI Studio](https://aistudio.google.com) | Free tier on selected models, no card, Indonesia listed as an available region |
| The fastest free API | [Groq](https://console.groq.com) | Permanent Free tier with published per-model rate limits |
| Many free models behind one key | [OpenRouter](https://openrouter.ai) | `:free` model variants, 50 requests/day without buying credits |
| A free API with no signup | [Pollinations](https://gen.pollinations.ai/docs/llm.txt?section=api) | Classic image endpoint needs no key, account, or payment |
| An API you can pay for in rupiah | [SUPERTOKEN](https://supertoken.id) | Prepaid quota from Rp5.000 with QRIS, plus a shared free tier (see disclosure) |

## How every entry is checked

1. **We link the source.** Every number comes from the provider's own documentation, pricing page, or official changelog, quoted and dated. Blog posts and other lists are never evidence.
2. **Trials are not free tiers.** Permanent free tiers, one-time trial credits, and dead free tiers are separate categories; a trial is never relabelled as a free tier.
3. **Unknown stays unknown.** If a fact could not be proven from a primary source — Indonesia availability, phone requirements, commercial use, training-data policy — the entry says "not verified" instead of guessing.
4. **Changes are dated.** Every change lands in the [CHANGELOG](CHANGELOG.md). Re-verification target: weekly for active free tiers.

Most free LLM API lists go stale: limits shrink, free tiers become trials, and retired products stay listed for years. This dataset separates the three, dates every row, and keeps the retired providers visible so you can see what changed.

## Free AI API tiers that are actually free

Permanent or recurring free tiers verified on 2026-12-30. 9 providers. [Search and filter them on the website](https://yanstd888.github.io/free-ai-api/).

| Service | What's free | Limits | Needs | API | Checked |
| --- | --- | --- | --- | --- | --- |
| [Google Gemini AI Studio (Gemini Developer API)](https://aistudio.google.com) | Permanent free tier on selected models | Per project RPM/TPM/RPD; exact model limits shown in AI Studio | Google account, no card for Free | OpenAI | 2026-12-30 |
| [Groq (GroqCloud)](https://console.groq.com) | Permanent Free tier | Per organization; e.g. gpt-oss models 10 RPM / 100 RPD / 8K TPM | Account, no card for Free | OpenAI | 2026-12-30 |
| [OpenRouter (free models)](https://openrouter.ai) | Permanent `:free` model variants | 20 RPM; 50 requests/day, or 1,000/day after buying 10 credits | Account, no card at 50/day | OpenAI | 2026-12-30 |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | Daily free allocation (Workers Free) | 10,000 Neurons/day, resets 00:00 UTC | Cloudflare account; card not verified | OpenAI | 2026-12-30 |
| [Alibaba Qwen / DashScope (Model Studio)](https://www.alibabacloud.com/help/en/model-studio/model-pricing) | Time-limited free quota per model (Singapore) | e.g. 1M tokens on qwen4-max International, valid 90 days | Alibaba Cloud account; card not verified | OpenAI + Anthropic | 2026-12-30 |
| [Zhipu GLM (Z.AI)](https://docs.z.ai/guides/overview/pricing) | Selected models priced Free | GLM-4.7-Flash, GLM-4.5-Flash, GLM-4.6V-Flash at $0; rate limits not published | Z.AI account; card not verified | OpenAI + Anthropic | 2026-12-30 |
| [NVIDIA NIM (build.nvidia.com)](https://build.nvidia.com/ibm) | Free to prototype, rate-limited | Up to 40 RPM for most models, no per-token billing | Verified account; card not verified | OpenAI | 2026-12-30 |
| [Pollinations](https://gen.pollinations.ai/docs/llm.txt?section=api) | Zero-price models; classic image endpoint keyless | 20 req/min and 2,000 rolling 24h per account; image 1 per 45s per IP | Positive Quest/paid balance for API models; none for classic image | OpenAI + Anthropic | 2026-12-30 |
| [SUPERTOKEN](https://supertoken.id) | Free tier for registered accounts, shared daily quota | 200M tokens/day shared across all users, resets 00:00 UTC (07:00 WIB) | Google or Telegram login, no credit card | OpenAI + Anthropic | 2026-12-30 |

## Trial credits, not permanent free tiers

One-time credits and evaluation trials. Useful, but they end — do not build on them as if they renew. 3 providers.

| Service | What's free | Limits | Needs | API | Checked |
| --- | --- | --- | --- | --- | --- |
| [Cerebras (Cerebras Inference)](https://cloud.cerebras.ai) | One-time trial credit, not a free tier | $5 credit, expires in 30 days | Verified payment method required | OpenAI | 2026-12-30 |
| [Cohere](https://cohere.com/pricing) | Trial key | 1,000 API calls/month; Chat 20 req/min per model | Account; card not verified | OpenAI | 2026-12-30 |
| [Fireworks AI](https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit) | One-time starter credit | $1 credit; 10 RPM without payment method | Payment method needed after credit runs out | OpenAI + Anthropic | 2026-12-30 |

## No free API tier anymore

Providers commonly listed as free that, as of 2026-12-30, offer no free API tier, or whose free API has retired. 7 providers.

| Service | What's free | Limits | Needs | API | Checked |
| --- | --- | --- | --- | --- | --- |
| [Mistral AI (Mistral Studio / La Plateforme)](https://console.mistral.ai) | No free API tier | Free mode covers Vibe/Studio only, no API usage; API calls return HTTP 402 | Paid billing required for API | OpenAI | 2026-12-30 |
| [Hugging Face Inference (Inference Providers)](https://huggingface.co) | No free credits for Free users | Free Users: no included monthly credits; PRO gets $2/month | Credits purchase or PRO required | OpenAI | 2026-12-30 |
| [SambaNova (SambaCloud)](https://docs.sambanova.ai/docs/en/models/rate-limits) | No free tier | Developer Tier needs linked payment method and purchased credits (HTTP 402 without) | Payment method + credits | OpenAI | 2026-12-30 |
| [Together AI](https://docs.together.ai/docs/administration/billing) | No free signup credits | Limited tier until first credit purchase of at least $15; no inference before that | First purchase ≥ $15 | OpenAI + Anthropic | 2026-12-30 |
| [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) | No published free tier | Pay per 1M tokens from topped-up balance | Top-up required | OpenAI + Anthropic | 2026-12-30 |
| [Moonshot / Kimi](https://platform.kimi.ai/docs/pricing/limits) | No free tier; voucher after top-up | Minimum recharge $1; $5 voucher at $5 cumulative recharge | Recharge required | OpenAI + Anthropic | 2026-12-30 |
| [GitHub Models](https://blog.github.com/changelog/2026-07-30-github-models-is-now-retired/) | Retired 2026-07-30 | Playground, catalog, inference API and BYOK unavailable to all customers | — | — | 2026-12-30 |

## Free LLM API with no credit card

"Free API no credit card" is the most common constraint developers search for. Read the **Needs** column above before signing up: several providers now require a verified payment method before any free credit is granted, and at least one widely listed "free tier" is a card-gated trial. Where the official docs do not state the card requirement, the entry says so rather than assuming no card is needed.

## Free AI API with no signup

Truly keyless, no-signup AI APIs are rare and usually rate-limited by IP. Most entries here require an account and a personal API key even when no payment is involved; the **Needs** column states this per provider. Never paste a shared or leaked API key from a public list into your app — get your own key from the provider.

## OpenAI-compatible free APIs

Most providers above expose an OpenAI-compatible endpoint, so tools like Cursor, Cline, Roo Code, and OpenCode can use them by setting a custom base URL and model name. Each provider detail below lists the official base URL where one is published. Anthropic-compatible endpoints are listed separately where officially documented. When a free tier's daily quota runs out (HTTP 429), the practical options are waiting for the reset stated in the entry, rotating to another free provider, or moving to a prepaid gateway — see the Indonesia section below.

## Free AI API for Indonesia: QRIS and rupiah payment

Indonesian developers face two extra frictions global lists ignore: phone/region verification and payment methods when free quotas end. This dataset marks Indonesia availability only where a provider's official source proves it; everywhere else it says not verified. For paid usage after free quotas, [SUPERTOKEN](https://supertoken.id) sells prepaid AI API quota in rupiah starting at Rp5.000 with QRIS payment and one OpenAI-compatible and Anthropic-compatible key (disclosure above; verified 2026-12-30, see its entry below). Daily free-AI updates in Indonesian: [@aiclub_id on Telegram](https://t.me/aiclub_id). Broader free AI tools list: [Awesome Free AI](https://github.com/yanstd888/awesome-free-ai).

## Provider details and primary sources

The full verified record for all 19 providers, exactly as checked on 2026-12-30. The same data is available as [data.json](data.json) and [data.csv](data.csv).

<details>
<summary><strong>Alibaba Qwen / DashScope (Model Studio)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** time-limited free quota per model (Singapore region)
- **Limits:** Free quotas listed apply only to Singapore region; contoh qwen4-max International 1 million tokens, qwen3.8-max International 1 million tokens; validity within 90 days from date you activate Model Studio, model is released, or application is approved (whichever is later); banyak model lain None/No free quota, mis. qwen3.7-max None, qwen3.7-plus No free quota
- **Reset:** tidak reset berkala; kuota berlaku dalam 90 hari sesuai ketentuan di atas
- **Credit card:** belum terverifikasi dari sumber primer yang dicek; aktivasi Model Studio diperlukan
- **Phone:** belum terverifikasi
- **Signup:** Akun Alibaba Cloud, aktifkan Model Studio region Singapore, buat API key region yang sama
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`
- **Example models:** qwen4-max; qwen3.8-max
- **Indonesia:** belum terverifikasi; free quota yang terbukti hanya untuk region Singapore, bukan bukti ketersediaan/eligibilitas Indonesia
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Free quota per model, bukan jatah akun universal; cek kolom Free quota tiap model dan scope International vs Global (baris Global qwen4-max/qwen3.8-max tidak menampilkan free quota).
- **Primary sources:** [source](https://www.alibabacloud.com/help/en/model-studio/model-pricing) · [source](https://www.alibabacloud.com/help/en/model-studio/base-url)

</details>
<details>
<summary><strong>Cloudflare Workers AI</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free tier permanen berupa alokasi harian (Workers Free), bukan trial sekali pakai
- **Limits:** 10,000 Neurons per day at no charge (Workers Free dan juga alokasi gratis yang sama di Workers Paid; di atas itu Workers Paid $0.011/1,000 Neurons, Workers Free harus upgrade). Neurons = ukuran GPU compute; konsumsi per model berbeda (mis. @cf/meta/llama-3.1-8b-instruct-fp8-fast 4119 neurons/M input tokens, 34868 neurons/M output tokens).
- **Reset:** All limits reset daily at 00:00 UTC
- **Credit card:** belum terverifikasi (pricing docs tidak menyatakan syarat kartu untuk Workers Free pada halaman yang dicek)
- **Phone:** belum terverifikasi
- **Signup:** ya (akun Cloudflare + API token/account ID untuk REST API)
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`
- **Example models:** @cf/meta/llama-3.1-8b-instruct; @cf/meta/llama-3.3-70b-instruct-fp8-fast; @cf/openai/gpt-oss-20b
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Notes:** Model contoh mengonsumsi alokasi Neurons harian; sebagian model frontier bisa mensyaratkan Workers Paid/prepaid credits (docs errors/pricing), jadi label 'gratis' selalu terikat alokasi 10.000 Neurons/hari, bukan unlimited per model.
- **Primary sources:** [source](https://developers.cloudflare.com/workers-ai/platform/pricing/) · [source](https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility)

</details>
<details>
<summary><strong>Google Gemini AI Studio (Gemini Developer API)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free tier permanen (model tertentu; bukan trial/credits sekali pakai menurut pricing page)
- **Limits:** Per project (bukan per API key), diukur RPM/TPM/RPD; angka per model teks utama tidak diterbitkan sebagai tabel tetap di docs — 'can be viewed in Google AI Studio' dan 'Specified rate limits are not guaranteed'. Contoh angka Free yang diterbitkan: gemini-transcribe-1 30 RPM / 100,000 TPM / 300 RPD. Input & output tokens model Free Tier bertanda 'Free of charge' (mis. gemini-4-hydrogen).
- **Reset:** RPD reset tengah malam Pacific time
- **Credit card:** tidak untuk Free (kualifikasi Free: active project/free trial; billing + minimum Prepay biasanya $5 baru untuk Tier 1)
- **Phone:** belum terverifikasi (docs menyebut sebagian project perlu verification, tanpa rincian telepon pada halaman yang dicek)
- **Signup:** ya (akun Google / project AI Studio)
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://generativelanguage.googleapis.com/v1beta/openai/`
- **Example models:** gemini-4-hydrogen; gemini-live-1; gemini-transcribe-1
- **Indonesia:** ya — Indonesia tercantum di daftar Available regions resmi
- **Commercial use / training data:** Training/data: Free Tier 'Content used to improve our products' / 'Used to improve our products: Yes' (Paid: No). Izin komersial spesifik: belum terverifikasi
- **Notes:** Jangan kutip RPM/RPD model Flash/Hydrogen dari blog; angka aktif hanya di AI Studio per project.
- **Primary sources:** [source](https://ai.google.dev/gemini-api/docs/pricing) · [source](https://ai.google.dev/gemini-api/docs/rate-limits) · [source](https://ai.google.dev/gemini-api/docs/available-regions)

</details>
<details>
<summary><strong>Groq (GroqCloud)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free tier permanen (Free tier; upgrade ke Developer berbayar)
- **Limits:** Per organization. Tabel rate-limits resmi yang terbaca 2026-12-30: openai/gpt-oss-120b, openai/gpt-oss-20b, qwen/qwen3.8-27b masing-masing 10 RPM / 100 RPD / 8K TPM / 200K TPD; openai/gpt-oss-safeguard-20b 3 RPM / 100 RPD / 2K TPM / 200K TPD; meta-llama/llama-prompt-guard-2-22m & -86m 10 RPM / 100 RPD / 15K TPM / 500K TPD; whisper-large-v3 & whisper-large-v3-turbo 10 RPM / 100 RPD / 1.8K audio seconds/hour / 7.2K audio seconds/day; canopylabs/orpheus-v1-english & orpheus-arabic-saudi 10 RPM / 100 RPD / 1.2K TPM / 3.6K TPD. Docs menyebut tabel ini 'high level summary' dan angka eksak organisasi ada di Limits page console.
- **Reset:** belum terverifikasi (docs hanya memberi header x-ratelimit-reset-*; jam reset harian tidak dinyatakan pada halaman yang dicek)
- **Credit card:** tidak untuk Free tier (payment method baru wajib saat upgrade ke Developer tier)
- **Phone:** belum terverifikasi
- **Signup:** ya (akun GroqCloud / API key)
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://api.groq.com/openai/v1`
- **Example models:** openai/gpt-oss-120b; openai/gpt-oss-20b; qwen/qwen3.8-27b
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Notes:** Ambiguitas sumber: teks hasil fetch halaman rate-limits menyebut 'limits shown below are the base limits for the Developer plan' padahal tabel yang tampil memuat angka kecil di atas (tab Free/Developer tidak ter-render dalam fetch). Verifikasi ulang tab-nya di browser sebelum publish angka sebagai 'Free Plan'.
- **Primary sources:** [source](https://console.groq.com/docs/rate-limits) · [source](https://console.groq.com/docs/billing-faqs) · [source](https://console.groq.com/docs/openai)

</details>
<details>
<summary><strong>NVIDIA NIM (build.nvidia.com)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free to prototype, rate-limited
- **Limits:** All models on build.nvidia.com are free to prototype with; free tier up to 40 requests per minute (RPM) for most models, with no per-token billing; personal rate limit shown in dashboard
- **Reset:** per menit untuk RPM; cap harian/total kredit tidak dinyatakan di halaman primer yang dicek
- **Credit card:** belum terverifikasi dari halaman primer yang dicek; create and verify account required to unlock full access
- **Phone:** belum terverifikasi
- **Signup:** Create and verify account di build.nvidia.com, generate API key dari model page/settings
- **OpenAI-compatible:** yes · **Anthropic-compatible:** belum terverifikasi · **Base URL:** `https://integrate.api.nvidia.com/v1`
- **Example models:** deepseek-ai/deepseek-v4-flash; deepseek-ai/deepseek-v4-pro
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Free untuk prototyping menurut FAQ resmi; izin production/komersial belum terverifikasi dari halaman yang dicek, setelah rate limit diarahkan ke partner endpoints/deploy NIM locally Training: belum terverifikasi
- **Notes:** Halaman build.nvidia.com yang ter-fetch ter-crawl 2026-11-14; angka 40 RPM adalah up to/for most models, bukan jaminan semua model/akun. Jangan tulis kredit 1.000/5.000 tanpa sumber primer.
- **Primary sources:** [source](https://build.nvidia.com/ibm) · [source](https://docs.api.nvidia.com/nim/reference/llm-apis)

</details>
<details>
<summary><strong>OpenRouter (free models)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free tier permanen untuk model varian :free (rate-limited), bukan credits sekali pakai
- **Limits:** Model ID berakhiran :free: 20 requests per minute; 50 requests per day bila total credits yang pernah dibeli <10; 1000 requests per day bila >=10 credits (1 credit = $1 USD; ceiling tinggi diberikan mulai 9 credits untuk rounding/fees).
- **Reset:** Counter harian per UTC day (free_model_daily_requests: requests recorded so far in the current UTC day); jam reset eksplisit untuk free-model cap tidak dinyatakan selain basis UTC day pada halaman yang dicek
- **Credit card:** tidak untuk 50/hari (tier <10 credits purchased); naik ke 1000/hari memerlukan pembelian credits
- **Phone:** belum terverifikasi
- **Signup:** ya (akun + API key)
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://openrouter.ai/api/v1`
- **Example models:** openrouter/free
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Data: prompt/completion tidak di-log secara default ('zero logging' kecuali opt-in); OpenRouter menyatakan bekerja dengan provider agar prompt/completion tidak di-log/dipakai training, provider yang log/tidak terkonfirmasi tidak di-route kecuali model training toggle dinyalakan. Izin komersial spesifik per model/provider: belum terverifikasi
- **Notes:** openrouter/free adalah router yang memilih free models; daftar model :free berubah, jadi jangan bekukan daftar model tanpa cek katalog saat publish.
- **Primary sources:** [source](https://openrouter.ai/docs/api_reference/limits.md) · [source](https://openrouter.ai/docs/faq.md) · [source](https://openrouter.ai/openrouter/free:free)

</details>
<details>
<summary><strong>Pollinations</strong> — active free · checked 2026-12-30</summary>

- **Free type:** zero-price models with positive-balance requirement; classic image endpoint without account
- **Limits:** Model free=true require positive Quest or paid balance that API key can use; free requests do not reserve/deduct credit except safety checks with safe; all zero-price models share 20 requests/minute per account (regain 1 slot every 3 seconds) dan 2,000 requests per rolling 24 hours per account, individual models can have lower rates; Free API Classic image: no key/no sign-in/no payment, 1 image per 45 seconds per IP, max fit 768x768, sana model
- **Reset:** rolling 24 hours, no midnight reset; tiap request dihitung tepat 24 jam
- **Credit card:** Classic image tanpa payment; model free API perlu positive Quest atau paid balance, syarat kartu untuk memperoleh balance belum terverifikasi
- **Phone:** belum terverifikasi
- **Signup:** Classic image tanpa akun; API model free perlu akun/API key dengan positive Quest atau paid balance
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://gen.pollinations.ai/v1`
- **Example models:** sana (Free API Classic image); model zero-price di GET /models?free=true (daftar berubah, cek katalog live)
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Jangan tulis tanpa syarat: zero-price bukan berarti balance nol bisa jalan; positive Quest/paid balance wajib untuk model free=true.
- **Primary sources:** [source](https://gen.pollinations.ai/docs/llm.txt?section=api) · [source](https://gen.pollinations.ai/docs/tag/quests)

</details>
<details>
<summary><strong>SUPERTOKEN</strong> — active free · checked 2026-12-30</summary>

- **Free type:** free tier for registered accounts, shared daily quota
- **Limits:** Free Tier limited to 200 million tokens per day across all users (shared, not per account), resets 00:00 UTC (07:00 WIB); shared public API key retired, wajib sign in dan pakai personal API key dari dashboard; RPM free tier tidak dinyatakan di halaman free live yang dicek (belum terverifikasi, jangan karang)
- **Reset:** harian 00:00 UTC / 07:00 WIB
- **Credit card:** tidak perlu kartu kredit menurut homepage live; free tier perlu akun terdaftar
- **Phone:** belum terverifikasi; login Google atau Telegram tanpa kata sandi menurut homepage live
- **Signup:** Masuk dengan Google atau Telegram, buat personal API key di dashboard, pakai model free tier
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://std.ai.id/v1`
- **Example models:** supertoken/DeepSeek-V4-Flash-0731; supertoken/GLM-5.3-Flash; supertoken/MiniMax-M2.7; supertoken/deepseek-v4.1-flash
- **Indonesia:** terbukti resmi untuk developer Indonesia: marketplace untuk developer Indonesia, harga rupiah, QRIS, reset WIB
- **Commercial use / training data:** Commercial: belum terverifikasi dari halaman free/pricing live yang dicek Training: belum terverifikasi
- **Notes:** Tidak ada API key yang disalin. Halaman free menyatakan Last verified: 2026-12-30. 429 di free tier berarti model tidak/belum masuk free tier menurut halaman tersebut.
- **Primary sources:** [source](https://std.ai.id/en/free/) · [source](https://std.ai.id/en/pricing/) · [source](https://std.ai.id/)

</details>
<details>
<summary><strong>Zhipu GLM (Z.AI)</strong> — active free · checked 2026-12-30</summary>

- **Free type:** specific models priced Free
- **Limits:** GLM-4.7-Flash Free/Free/Free/Free (input/cached input/cached storage/output per 1M tokens); GLM-4.5-Flash Free; GLM-4.6V-Flash Free; rate limit/concurrency untuk model free tersebut tidak dinyatakan di halaman pricing yang dicek
- **Reset:** tidak dinyatakan di sumber primer yang dicek
- **Credit card:** belum terverifikasi
- **Phone:** belum terverifikasi
- **Signup:** Buat akun Z.AI dan API key standard model API; jangan pakai endpoint Coding Plan untuk standard API
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://api.z.ai/api/paas/v4`
- **Example models:** GLM-4.7-Flash; GLM-4.5-Flash; GLM-4.6V-Flash
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Halaman pricing updated 2026-12-02. Endpoint standard API adalah /api/paas/v4; /api/coding/paas/v4 adalah Coding Plan dan billing-nya berbeda.
- **Primary sources:** [source](https://docs.z.ai/guides/overview/pricing) · [source](https://docs.z.ai/devpack/notice/api-key-management)

</details>
<details>
<summary><strong>Cerebras (Cerebras Inference)</strong> — trial or credits · checked 2026-12-30</summary>

- **Free type:** trial/credits sekali pakai — BUKAN free tier permanen. Docs eksplisit: 'Cerebras doesn't currently offer a no-cost tier that renews automatically or a per-model always-free allowance.'
- **Limits:** $5 free credits untuk akun baru setelah verified payment method, kedaluwarsa 30 hari setelah diberikan, berlaku semua public models. Rate limit Free Trial per organization: inkling-2-small 15 RPM / 30K uncached TPM / 150K total TPM / 1M TPH / 1M TPD; gpt-oss-120b 5 RPM / 30K uncached TPM / 90K total TPM / 1M TPH / 1M TPD; qwen-3.8-27b 300 RPM / 150K uncached TPM / 750K total TPM (sementara, dari standar 450K) / TPH N/A / TPD N/A. Image: 2 per request, 10 MiB total payload.
- **Reset:** Tidak ada reset tetap: token bucket, kapasitas refill terus-menerus (continuous replenishment). Credits kedaluwarsa 30 hari.
- **Credit card:** verified payment method wajib untuk mengaktifkan credits/API (docs tidak membatasi hanya kartu kredit pada halaman yang dicek); tanpa itu Playground/API inactive
- **Phone:** belum terverifikasi
- **Signup:** ya
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://api.cerebras.ai/v1`
- **Example models:** gpt-oss-120b; qwen-3.8-27b; inkling-2-small
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Notes:** Model contoh adalah model yang bisa diakses selama trial credits, bukan gratis permanen. Setelah credits habis/kedaluwarsa akses berhenti sampai beli credits.
- **Primary sources:** [source](https://inference-docs.cerebras.ai/support/rate-limits) · [source](https://inference-docs.cerebras.ai/resources/openai)

</details>
<details>
<summary><strong>Cohere</strong> — trial or credits · checked 2026-12-30</summary>

- **Free type:** trial key
- **Limits:** Trial keys limited to 1,000 API calls a month; Chat 20 req/min per model; Embed 2,000 inputs/min; Embed (Images) 5 inputs/min; Rerank 10 req/min; Tokenize 100 req/min; Audio Transcriptions 20 req/min, 1,000 req/month
- **Reset:** per bulan untuk cap 1.000 calls; tanggal/jam reset persis tidak dinyatakan di sumber primer yang dicek
- **Credit card:** belum terverifikasi dari sumber primer yang dicek; trial key otomatis dibuat saat akun dibuat menurut halaman pricing
- **Phone:** belum terverifikasi
- **Signup:** Buat akun Cohere; trial API key otomatis dibuat, atau buat trial key di API keys page dashboard
- **OpenAI-compatible:** yes · **Anthropic-compatible:** belum terverifikasi · **Base URL:** `https://api.cohere.ai/compatibility/v1`
- **Example models:** Command A+; Command A; Command R+; Command R; Command R7B; North Mini Code
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Trial key tidak diizinkan untuk production atau commercial purposes menurut halaman pricing resmi Training: belum terverifikasi
- **Notes:** Evaluation key gratis dengan limit production hanya diberikan Cohere via sales, bukan self-serve umum.
- **Primary sources:** [source](https://docs.cohere.com/docs/rate-limits) · [source](https://cohere.com/pricing) · [source](https://docs.cohere.com/docs/compatibility-api)

</details>
<details>
<summary><strong>Fireworks AI</strong> — trial or credits · checked 2026-12-30</summary>

- **Free type:** one-time starter credit
- **Limits:** $1 starter credit; setelah habis tanpa payment method akun suspended sampai payment method ditambah; account-wide request limit: no payment method or no credits 10 RPM, payment method and active credits 6,000 RPM maximum
- **Reset:** tidak ada reset berkala yang dinyatakan; kredit habis = tambah payment method/credits
- **Credit card:** payment method wajib untuk melanjutkan setelah $1 credit habis; syarat kartu saat signup awal belum terverifikasi dari halaman ini
- **Phone:** belum terverifikasi
- **Signup:** Buat akun Fireworks, buat API key, pakai $1 starter credit; tambah payment method dan credits untuk lanjut
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://api.fireworks.ai/inference/v1`
- **Example models:** accounts/fireworks/models/kimi-k3
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Masa berlaku $1 starter credit tidak dinyatakan di halaman primer yang dicek.
- **Primary sources:** [source](https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit) · [source](https://docs.fireworks.ai/guides/quotas_usage/account-quotas) · [source](https://docs.fireworks.ai/tools-sdks/anthropic-compatibility)

</details>
<details>
<summary><strong>DeepSeek</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** no published free tier
- **Limits:** Berbayar per 1M tokens; expense = number of tokens x price, deducted from topped-up balance or granted balance, granted balance dipakai dulu; concurrency limit deepseek-flash 2500, deepseek-v4-pro 500; tidak ada jumlah free/granted balance untuk akun baru yang dinyatakan di halaman pricing
- **Reset:** tidak berlaku untuk free tier; off-peak half peak, peak 01:00-04:00 dan 06:00-10:00 UTC Mon-Fri excl. Chinese public holidays
- **Credit card:** top-up balance diperlukan bila tidak ada granted balance; metode pembayaran persis belum terverifikasi dari halaman pricing
- **Phone:** belum terverifikasi
- **Signup:** Buat akun di platform DeepSeek, buat API key, top up balance
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://api.deepseek.com`
- **Example models:** deepseek-flash; deepseek-v4-pro
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Granted balance disebut sebagai bucket deduksi, tetapi jumlah/penerima/validitas untuk signup baru tidak dinyatakan; jangan ditulis sebagai free credit pasti.
- **Primary sources:** [source](https://api-docs.deepseek.com/quick_start/pricing)

</details>
<details>
<summary><strong>GitHub Models</strong> — retired · checked 2026-12-30</summary>

- **Free type:** sudah retired — tidak ada free tier/API lagi per tanggal cek
- **Limits:** Tidak ada: sejak 30 Juli 2026 playground, model catalog, inference API, dan BYOK 'no longer available to any customer, including existing customers with active usage'. Limit prototyping historis tidak dicantumkan sebagai limit aktif.
- **Reset:** tidak berlaku (layanan retired)
- **Credit card:** tidak berlaku (layanan retired)
- **Phone:** tidak berlaku (layanan retired)
- **Signup:** tidak berlaku — signup tidak membuka layanan yang sudah retired
- **OpenAI-compatible:** False · **Anthropic-compatible:** not verified · **Base URL:** —
- **Example models:** —
- **Indonesia:** belum terverifikasi (layanan retired untuk semua customer menurut changelog)
- **Commercial use / training data:** tidak berlaku (layanan retired)
- **Notes:** Jangan masukkan GitHub Models ke daftar free API aktif. GitHub mengarahkan kebutuhan model access ke Microsoft Foundry dan workflow di GitHub ke Copilot.
- **Primary sources:** [source](https://blog.github.com/changelog/2026-07-30-github-models-is-now-retired/)

</details>
<details>
<summary><strong>Hugging Face Inference (Inference Providers)</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** tidak ada free credits untuk Free users per tanggal cek — pay-as-you-go / beli credits / upgrade PRO
- **Limits:** Included monthly credits: Free Users = None (extra usage: yes, credits purchase required); PRO Users $2.00/bulan; Team/Enterprise $2.00 per seat/bulan. Jadi allowance API gratis akun Free = $0 menurut pricing docs saat ini.
- **Reset:** Credits PRO/Team/Enterprise dikreditkan tiap bulan; untuk Free tidak berlaku karena tidak ada credits
- **Credit card:** belum terverifikasi untuk signup; penggunaan Inference Providers sebagai Free user memerlukan pembelian credits
- **Phone:** belum terverifikasi
- **Signup:** ya (akun + token) untuk memakai router; signup saja tidak memberi credits
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://router.huggingface.co/v1`
- **Example models:** —
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Notes:** Angka lama $0.10/bulan untuk Free yang beredar di forum/blog TIDAK dipakai: pricing docs resmi yang dicek menyatakan Free Users None. hf-inference pun berbayar setelah included credits (bila ada).
- **Primary sources:** [source](https://huggingface.co/docs/inference-providers/en/pricing) · [source](https://huggingface.co/docs/inference-providers/index.md)

</details>
<details>
<summary><strong>Mistral AI (Mistral Studio / La Plateforme)</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** tidak ada free API tier per tanggal cek — Free mode hanya monthly allowance untuk mencoba Vibe dan Studio, 'but no API usage'
- **Limits:** API gratis: 0. API key bisa dibuat di Studio, tetapi model requests (mis. chat completions) gagal HTTP 402 code 2314 sampai pay-as-you-go prepaid credits diaktifkan atau pindah ke Pro/Max/Team. Rate limit API berbayar per model: tokens per minute + requests per second, angka organisasi di Admin Panel > API > Rate limits.
- **Reset:** tidak berlaku untuk API gratis (tidak ada allowance API); included monthly usage plan berbayar renew tiap bulan
- **Credit card:** Free mode: no credit card required (glossary docs), tetapi itu tidak memberi akses API; API memerlukan billing activation/pay-as-you-go atau plan berbayar
- **Phone:** belum terverifikasi
- **Signup:** ya untuk akun/Free mode; tetap tidak membuka API gratis
- **OpenAI-compatible:** yes · **Anthropic-compatible:** not verified · **Base URL:** `https://api.mistral.ai/openai/v1`
- **Example models:** —
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Notes:** Endpoint OpenAI-compatible resmi berstatus public preview di https://api.mistral.ai/openai/v1 (native: https://api.mistral.ai/v1). Jangan daftarkan Mistral sebagai free API; Experiment/free API lama tidak terbukti di docs saat ini.
- **Primary sources:** [source](https://docs.mistral.ai/admin/billing-usage/usage-limits) · [source](https://docs.mistral.ai/resources/glossary) · [source](https://docs.mistral.ai/inference/conversations/chat-completion)

</details>
<details>
<summary><strong>Moonshot / Kimi</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** no free tier; voucher only after top-up
- **Limits:** Minimum recharge $1 required to start using the API; when cumulative recharge reaches $5, you receive a $5 voucher; vouchers do not count towards cumulative recharge total; rate limits berdasarkan cumulative recharge
- **Reset:** tidak berlaku; validitas voucher tidak dinyatakan di halaman limits yang dicek
- **Credit card:** recharge minimal $1 wajib; metode pembayaran persis belum terverifikasi dari halaman limits
- **Phone:** belum terverifikasi
- **Signup:** Sign in Kimi API Platform, recharge minimal $1, buat API key
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://api.moonshot.ai/v1`
- **Example models:** kimi-k3.1-pro; kimi-k3
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Notes:** Voucher $5 bukan free tier: hanya setelah cumulative recharge mencapai $5.
- **Primary sources:** [source](https://platform.kimi.ai/docs/pricing/limits) · [source](https://platform.kimi.ai/docs/api/overview)

</details>
<details>
<summary><strong>SambaNova (SambaCloud)</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** no free tier as of check date
- **Limits:** Developer Tier untuk semua akun: perlu linked payment method dan purchased credits; tanpa payment method / credits habis return HTTP 402 PAYMENT_METHOD_REQUIRED; Developer Tier 20M tokens/day across all models; gpt-oss-120b 60 RPM / 12,000 RPD; gemma-4-31B-it 60 RPM / 12,000 RPD
- **Reset:** RPM/RPD/TPD; jam reset persis tidak dinyatakan, header x-ratelimit-reset-* menunjukkan waktu reset
- **Credit card:** payment method wajib ditautkan dan credits dibeli untuk memanggil API menurut docs per update 2026-12-28
- **Phone:** belum terverifikasi
- **Signup:** Akun SambaCloud lalu Billing page untuk link payment method dan beli credits
- **OpenAI-compatible:** yes · **Anthropic-compatible:** belum terverifikasi · **Base URL:** `https://api.sambanova.ai/v1`
- **Example models:** gpt-oss-120b; gemma-4-31B-it
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Semua model SambaCloud adalah Preview: evaluation purposes and developer experimentation only, should not be used in production environments Training: belum terverifikasi
- **Notes:** Klaim free tier lama (20 RPD dll) TIDAK dipakai: docs resmi updated 2026-12-28T18:37:46.999Z menyatakan Developer Tier untuk semua akun dan 402 tanpa payment/credits.
- **Primary sources:** [source](https://docs.sambanova.ai/docs/en/models/rate-limits) · [source](https://docs.sambanova.ai/docs/en/integrations/n8n)

</details>
<details>
<summary><strong>Together AI</strong> — no free tier · checked 2026-12-30</summary>

- **Free type:** no free signup credits
- **Limits:** New organizations don't receive free credits when they sign up; Limited tier sampai first credit purchase at least $15: tidak bisa run inference (402), create API keys, invite members, playground, dedicated endpoints, upload models; setelah pembelian pertama top-up $5-$50,000; credits don't expire; balance $0 return 402
- **Reset:** tidak berlaku; prepaid credits tidak kedaluwarsa menurut docs
- **Credit card:** pembelian kredit pertama minimal $15 wajib untuk membuka inference/API key; metode kartu persis belum diverifikasi di halaman ini
- **Phone:** belum terverifikasi
- **Signup:** Buat organisasi Together AI, beli kredit pertama minimal $15, lalu buat API key
- **OpenAI-compatible:** yes · **Anthropic-compatible:** yes · **Base URL:** `https://api.together.ai/v1`
- **Example models:** zai-org/GLM-5.3; zai-org/GLM-5.3-Flash; deepseek-ai/DeepSeek-V4.1-Flash-1017
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek untuk free tier karena tidak ada free tier signup Training: belum terverifikasi
- **Notes:** Free credits hanya lewat program seperti Startup Accelerator dan invite-only research credits program for students; free credits tidak mengangkat Limited tier.
- **Primary sources:** [source](https://docs.together.ai/docs/administration/billing) · [source](https://docs.together.ai/docs/inference/openai-compatibility) · [source](https://docs.together.ai/docs/inference/messages-api)

</details>
## FAQ

**What is the best free LLM API?** There is no single best; it depends on your constraint. For a permanent free tier with an OpenAI-compatible endpoint, start from the first table and compare daily limits and reset times. For coding agents, daily request caps matter more than token caps.

**Which free AI APIs need no credit card?** Check the Needs column per provider; requirements change often and several former no-card free tiers now gate credits behind a verified payment method.

**Is there a free ChatGPT or Claude API?** No. OpenAI and Anthropic do not offer a general free API tier; free access to their models comes through aggregators' free model variants or prepaid gateways, which is why they are not listed as free providers here.

**Can I use free tiers commercially?** Only where the provider's terms allow it. Trial keys in particular often forbid production and commercial use; each entry records what the official source states.

**Why do other lists show different limits?** Free tiers change frequently and many lists copy each other. Every number here is dated 2026-12-30 and linked to its primary source so you can check it yourself.

## Contributing

Corrections with primary-source links are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Unknown values stay empty or "not verified"; affiliate and referral links are stripped to clean official URLs.

## Community and sponsor

New free AI services every week on [Telegram @aiclub_id](https://t.me/aiclub_id).

**[SUPERTOKEN](https://supertoken.id)** sells prepaid AI API quota in rupiah and offers a free tier. It is run by the maintainer of this list and follows the same rules as every other entry.

## Disclaimer

Please do not abuse free tiers, or providers will remove them. Limits change often; the provider's own page is the final word.

## License

Dataset and documentation: [CC0 1.0](LICENSE) — copy, quote, and build on it freely; attribution appreciated. Provider names and trademarks belong to their owners.

Updated: 2026-12-30
