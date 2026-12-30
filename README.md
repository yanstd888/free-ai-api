# Awesome Free AI API

A verified dataset of **free AI API** and **free LLM API** tiers — permanent free tiers, trial credits, and providers that no longer offer a free API at all — checked against each provider's own documentation and pricing pages on **2026-12-30**. Every entry states the published limits, credit-card and phone requirements, signup friction, OpenAI-compatible and Anthropic-compatible base URLs, Indonesia availability where officially proven, and the primary source. Machine-readable copies: [data.json](data.json) and [data.csv](data.csv).

Most free LLM API lists go stale: limits shrink, free tiers become trials, and retired products stay listed for years. This list separates **permanent free tiers** from **trial credits** and **dead free tiers**, dates every row, and records changes in the [CHANGELOG](CHANGELOG.md). If a fact could not be proven from a primary source, it says "not verified" instead of guessing.

> **Disclosure:** This repository is maintained by Yan ([@yanstd888](https://github.com/yanstd888)), owner of [SUPERTOKEN](https://supertoken.id) and the [AICLUB Telegram channel](https://t.me/aiclub_id). SUPERTOKEN appears below under the same rules and evidence standard as every other provider; it is not ranked first and its limits are not embellished. All links are clean official URLs — no affiliate or referral links.

## Free AI API tiers that are actually free

Permanent or recurring free tiers verified on 2026-12-30 (9 providers):

| Provider | Free type | Limits (as published) | Card | Signup | OpenAI-compatible | Checked |
|---|---|---|---|---|---|---|
| [Google Gemini AI Studio (Gemini Developer API)](https://aistudio.google.com) | free tier permanen (model tertentu; bukan trial/credits sekali pakai menurut pricing page) | Per project (bukan per API key), diukur RPM/TPM/RPD; angka per model teks utama tidak diterbitkan sebagai tabel tetap di docs — 'can be viewed in Google AI Studio' dan 'Specified rate limits are not guaranteed'. Contoh angka Free yang diterbitkan: gemini-transcribe-1 30 RPM / 100,000 TPM / 300 RPD. Input & output token | tidak untuk Free (kualifikasi Free: active project/free trial; billing + minimum Prepay bi | ya (akun Google / project AI Studio) | True | 2026-12-30 |
| [Groq (GroqCloud)](https://console.groq.com) | free tier permanen (Free tier; upgrade ke Developer berbayar) | Per organization. Tabel rate-limits resmi yang terbaca 2026-12-30: openai/gpt-oss-120b, openai/gpt-oss-20b, qwen/qwen3.8-27b masing-masing 10 RPM / 100 RPD / 8K TPM / 200K TPD; openai/gpt-oss-safeguard-20b 3 RPM / 100 RPD / 2K TPM / 200K TPD; meta-llama/llama-prompt-guard-2-22m & -86m 10 RPM / 100 RPD / 15K TPM / 500K  | tidak untuk Free tier (payment method baru wajib saat upgrade ke Developer tier) | ya (akun GroqCloud / API key) | True | 2026-12-30 |
| [OpenRouter (free models)](https://openrouter.ai) | free tier permanen untuk model varian :free (rate-limited), bukan credits sekali pakai | Model ID berakhiran :free: 20 requests per minute; 50 requests per day bila total credits yang pernah dibeli <10; 1000 requests per day bila >=10 credits (1 credit = $1 USD; ceiling tinggi diberikan mulai 9 credits untuk rounding/fees). | tidak untuk 50/hari (tier <10 credits purchased); naik ke 1000/hari memerlukan pembelian c | ya (akun + API key) | True | 2026-12-30 |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | free tier permanen berupa alokasi harian (Workers Free), bukan trial sekali pakai | 10,000 Neurons per day at no charge (Workers Free dan juga alokasi gratis yang sama di Workers Paid; di atas itu Workers Paid $0.011/1,000 Neurons, Workers Free harus upgrade). Neurons = ukuran GPU compute; konsumsi per model berbeda (mis. @cf/meta/llama-3.1-8b-instruct-fp8-fast 4119 neurons/M input tokens, 34868 neuro | belum terverifikasi (pricing docs tidak menyatakan syarat kartu untuk Workers Free pada ha | ya (akun Cloudflare + API token/account ID untuk REST API) | True | 2026-12-30 |
| [Alibaba Qwen / DashScope (Model Studio)](https://www.alibabacloud.com/help/en/model-studio/model-pricing) | time-limited free quota per model (Singapore region) | Free quotas listed apply only to Singapore region; contoh qwen4-max International 1 million tokens, qwen3.8-max International 1 million tokens; validity within 90 days from date you activate Model Studio, model is released, or application is approved (whichever is later); banyak model lain None/No free quota, mis. qwen | belum terverifikasi dari sumber primer yang dicek; aktivasi Model Studio diperlukan | Akun Alibaba Cloud, aktifkan Model Studio region Singapore, buat API key region yang sama | True | 2026-12-30 |
| [Zhipu GLM (Z.AI)](https://docs.z.ai/guides/overview/pricing) | specific models priced Free | GLM-4.7-Flash Free/Free/Free/Free (input/cached input/cached storage/output per 1M tokens); GLM-4.5-Flash Free; GLM-4.6V-Flash Free; rate limit/concurrency untuk model free tersebut tidak dinyatakan di halaman pricing yang dicek | belum terverifikasi | Buat akun Z.AI dan API key standard model API; jangan pakai endpoint Coding Plan untuk sta | True | 2026-12-30 |
| [NVIDIA NIM (build.nvidia.com)](https://build.nvidia.com/ibm) | free to prototype, rate-limited | All models on build.nvidia.com are free to prototype with; free tier up to 40 requests per minute (RPM) for most models, with no per-token billing; personal rate limit shown in dashboard | belum terverifikasi dari halaman primer yang dicek; create and verify account required to  | Create and verify account di build.nvidia.com, generate API key dari model page/settings | True | 2026-12-30 |
| [Pollinations](https://gen.pollinations.ai/docs/llm.txt?section=api) | zero-price models with positive-balance requirement; classic image endpoint without account | Model free=true require positive Quest or paid balance that API key can use; free requests do not reserve/deduct credit except safety checks with safe; all zero-price models share 20 requests/minute per account (regain 1 slot every 3 seconds) dan 2,000 requests per rolling 24 hours per account, individual models can ha | Classic image tanpa payment; model free API perlu positive Quest atau paid balance, syarat | Classic image tanpa akun; API model free perlu akun/API key dengan positive Quest atau pai | True | 2026-12-30 |
| [SUPERTOKEN](https://supertoken.id) | free tier for registered accounts, shared daily quota | Free Tier limited to 200 million tokens per day across all users (shared, not per account), resets 00:00 UTC (07:00 WIB); shared public API key retired, wajib sign in dan pakai personal API key dari dashboard; RPM free tier tidak dinyatakan di halaman free live yang dicek (belum terverifikasi, jangan karang) | tidak perlu kartu kredit menurut homepage live; free tier perlu akun terdaftar | Masuk dengan Google atau Telegram, buat personal API key di dashboard, pakai model free ti | True | 2026-12-30 |

## Trial credits, not permanent free tiers

One-time credits and evaluation trials. Useful, but they end — do not build on them as if they renew (3 providers):

| Provider | Free type | Limits (as published) | Card | Signup | OpenAI-compatible | Checked |
|---|---|---|---|---|---|---|
| [Cerebras (Cerebras Inference)](https://cloud.cerebras.ai) | trial/credits sekali pakai — BUKAN free tier permanen. Docs eksplisit: 'Cerebras doesn't currently offer a no-cost tier that renews automatically or a per-model always-free allowan | $5 free credits untuk akun baru setelah verified payment method, kedaluwarsa 30 hari setelah diberikan, berlaku semua public models. Rate limit Free Trial per organization: inkling-2-small 15 RPM / 30K uncached TPM / 150K total TPM / 1M TPH / 1M TPD; gpt-oss-120b 5 RPM / 30K uncached TPM / 90K total TPM / 1M TPH / 1M T | verified payment method wajib untuk mengaktifkan credits/API (docs tidak membatasi hanya k | ya | True | 2026-12-30 |
| [Cohere](https://cohere.com/pricing) | trial key | Trial keys limited to 1,000 API calls a month; Chat 20 req/min per model; Embed 2,000 inputs/min; Embed (Images) 5 inputs/min; Rerank 10 req/min; Tokenize 100 req/min; Audio Transcriptions 20 req/min, 1,000 req/month | belum terverifikasi dari sumber primer yang dicek; trial key otomatis dibuat saat akun dib | Buat akun Cohere; trial API key otomatis dibuat, atau buat trial key di API keys page dash | True | 2026-12-30 |
| [Fireworks AI](https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit) | one-time starter credit | $1 starter credit; setelah habis tanpa payment method akun suspended sampai payment method ditambah; account-wide request limit: no payment method or no credits 10 RPM, payment method and active credits 6,000 RPM maximum | payment method wajib untuk melanjutkan setelah $1 credit habis; syarat kartu saat signup a | Buat akun Fireworks, buat API key, pakai $1 starter credit; tambah payment method dan cred | True | 2026-12-30 |

## No free API tier anymore

Providers commonly listed as free that, as of 2026-12-30, offer no free API tier, or whose free API has retired (7 providers):

| Provider | Free type | Limits (as published) | Card | Signup | OpenAI-compatible | Checked |
|---|---|---|---|---|---|---|
| [Mistral AI (Mistral Studio / La Plateforme)](https://console.mistral.ai) | tidak ada free API tier per tanggal cek — Free mode hanya monthly allowance untuk mencoba Vibe dan Studio, 'but no API usage' | API gratis: 0. API key bisa dibuat di Studio, tetapi model requests (mis. chat completions) gagal HTTP 402 code 2314 sampai pay-as-you-go prepaid credits diaktifkan atau pindah ke Pro/Max/Team. Rate limit API berbayar per model: tokens per minute + requests per second, angka organisasi di Admin Panel > API > Rate limit | Free mode: no credit card required (glossary docs), tetapi itu tidak memberi akses API; AP | ya untuk akun/Free mode; tetap tidak membuka API gratis | True | 2026-12-30 |
| [Hugging Face Inference (Inference Providers)](https://huggingface.co) | tidak ada free credits untuk Free users per tanggal cek — pay-as-you-go / beli credits / upgrade PRO | Included monthly credits: Free Users = None (extra usage: yes, credits purchase required); PRO Users $2.00/bulan; Team/Enterprise $2.00 per seat/bulan. Jadi allowance API gratis akun Free = $0 menurut pricing docs saat ini. | belum terverifikasi untuk signup; penggunaan Inference Providers sebagai Free user memerlu | ya (akun + token) untuk memakai router; signup saja tidak memberi credits | True | 2026-12-30 |
| [GitHub Models](https://blog.github.com/changelog/2026-07-30-github-models-is-now-retired/) | sudah retired — tidak ada free tier/API lagi per tanggal cek | Tidak ada: sejak 30 Juli 2026 playground, model catalog, inference API, dan BYOK 'no longer available to any customer, including existing customers with active usage'. Limit prototyping historis tidak dicantumkan sebagai limit aktif. | tidak berlaku (layanan retired) | tidak berlaku — signup tidak membuka layanan yang sudah retired | False | 2026-12-30 |
| [SambaNova (SambaCloud)](https://docs.sambanova.ai/docs/en/models/rate-limits) | no free tier as of check date | Developer Tier untuk semua akun: perlu linked payment method dan purchased credits; tanpa payment method / credits habis return HTTP 402 PAYMENT_METHOD_REQUIRED; Developer Tier 20M tokens/day across all models; gpt-oss-120b 60 RPM / 12,000 RPD; gemma-4-31B-it 60 RPM / 12,000 RPD | payment method wajib ditautkan dan credits dibeli untuk memanggil API menurut docs per upd | Akun SambaCloud lalu Billing page untuk link payment method dan beli credits | True | 2026-12-30 |
| [Together AI](https://docs.together.ai/docs/administration/billing) | no free signup credits | New organizations don't receive free credits when they sign up; Limited tier sampai first credit purchase at least $15: tidak bisa run inference (402), create API keys, invite members, playground, dedicated endpoints, upload models; setelah pembelian pertama top-up $5-$50,000; credits don't expire; balance $0 return 40 | pembelian kredit pertama minimal $15 wajib untuk membuka inference/API key; metode kartu p | Buat organisasi Together AI, beli kredit pertama minimal $15, lalu buat API key | True | 2026-12-30 |
| [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) | no published free tier | Berbayar per 1M tokens; expense = number of tokens x price, deducted from topped-up balance or granted balance, granted balance dipakai dulu; concurrency limit deepseek-flash 2500, deepseek-v4-pro 500; tidak ada jumlah free/granted balance untuk akun baru yang dinyatakan di halaman pricing | top-up balance diperlukan bila tidak ada granted balance; metode pembayaran persis belum t | Buat akun di platform DeepSeek, buat API key, top up balance | True | 2026-12-30 |
| [Moonshot / Kimi](https://platform.kimi.ai/docs/pricing/limits) | no free tier; voucher only after top-up | Minimum recharge $1 required to start using the API; when cumulative recharge reaches $5, you receive a $5 voucher; vouchers do not count towards cumulative recharge total; rate limits berdasarkan cumulative recharge | recharge minimal $1 wajib; metode pembayaran persis belum terverifikasi dari halaman limit | Sign in Kimi API Platform, recharge minimal $1, buat API key | True | 2026-12-30 |

## Free LLM API with no credit card

"Free API no credit card" is the most common constraint developers search for. Read the **Card** column above before signing up: several providers now require a verified payment method before any free credit is granted, and at least one widely listed "free tier" is a card-gated trial. Where the official docs do not state the card requirement, the entry says so rather than assuming no card is needed.

## Free AI API with no signup

Truly keyless, no-signup AI APIs are rare and usually rate-limited by IP. Most entries here require an account and a personal API key even when no payment is involved; the **Signup** column states this per provider. Never paste a shared or leaked API key from a public list into your app — get your own key from the provider.

## OpenAI-compatible free APIs

Most providers above expose an OpenAI-compatible endpoint, so tools like Cursor, Cline, Roo Code, and OpenCode can use them by setting a custom base URL and model name. Each provider detail below lists the official base URL where one is published. Anthropic-compatible endpoints are listed separately where officially documented. When a free tier's daily quota runs out (HTTP 429), the practical options are waiting for the reset stated in the entry, rotating to another free provider, or moving to a prepaid gateway — see the Indonesia section below.

## Free AI API for Indonesia: QRIS and rupiah payment

Indonesian developers face two extra frictions global lists ignore: phone/region verification and payment methods when free quotas end. This dataset marks Indonesia availability only where a provider's official source proves it; everywhere else it says not verified. For paid usage after free quotas, [SUPERTOKEN](https://supertoken.id) sells prepaid AI API quota in rupiah starting at Rp5.000 with QRIS payment and one OpenAI-compatible and Anthropic-compatible key (disclosure above; verified 2026-12-30, see its entry below). Daily free-AI updates in Indonesian: [@aiclub_id on Telegram](https://t.me/aiclub_id). Broader free AI tools list: [Awesome Free AI](https://github.com/yanstd888/awesome-free-ai).

## Provider details and primary sources

### Google Gemini AI Studio (Gemini Developer API)

- **Status:** active_free · **Free type:** free tier permanen (model tertentu; bukan trial/credits sekali pakai menurut pricing page)
- **Limits:** Per project (bukan per API key), diukur RPM/TPM/RPD; angka per model teks utama tidak diterbitkan sebagai tabel tetap di docs — 'can be viewed in Google AI Studio' dan 'Specified rate limits are not guaranteed'. Contoh angka Free yang diterbitkan: gemini-transcribe-1 30 RPM / 100,000 TPM / 300 RPD. Input & output tokens model Free Tier bertanda 'Free of charge' (mis. gemini-4-hydrogen).
- **Reset:** RPD reset tengah malam Pacific time · **Credit card:** tidak untuk Free (kualifikasi Free: active project/free trial; billing + minimum Prepay biasanya $5 baru untuk Tier 1) · **Phone:** belum terverifikasi (docs menyebut sebagian project perlu verification, tanpa rincian telepon pada halaman yang dicek) · **Signup:** ya (akun Google / project AI Studio)
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://generativelanguage.googleapis.com/v1beta/openai/
- **Example free models:** gemini-4-hydrogen; gemini-live-1; gemini-transcribe-1
- **Indonesia:** ya — Indonesia tercantum di daftar Available regions resmi
- **Commercial use / training data:** Training/data: Free Tier 'Content used to improve our products' / 'Used to improve our products: Yes' (Paid: No). Izin komersial spesifik: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://ai.google.dev/gemini-api/docs/pricing, https://ai.google.dev/gemini-api/docs/rate-limits, https://ai.google.dev/gemini-api/docs/available-regions
- **Notes:** Jangan kutip RPM/RPD model Flash/Hydrogen dari blog; angka aktif hanya di AI Studio per project.

### Groq (GroqCloud)

- **Status:** active_free · **Free type:** free tier permanen (Free tier; upgrade ke Developer berbayar)
- **Limits:** Per organization. Tabel rate-limits resmi yang terbaca 2026-12-30: openai/gpt-oss-120b, openai/gpt-oss-20b, qwen/qwen3.8-27b masing-masing 10 RPM / 100 RPD / 8K TPM / 200K TPD; openai/gpt-oss-safeguard-20b 3 RPM / 100 RPD / 2K TPM / 200K TPD; meta-llama/llama-prompt-guard-2-22m & -86m 10 RPM / 100 RPD / 15K TPM / 500K TPD; whisper-large-v3 & whisper-large-v3-turbo 10 RPM / 100 RPD / 1.8K audio seconds/hour / 7.2K audio seconds/day; canopylabs/orpheus-v1-english & orpheus-arabic-saudi 10 RPM / 100 RPD / 1.2K TPM / 3.6K TPD. Docs menyebut tabel ini 'high level summary' dan angka eksak organisasi ada di Limits page console.
- **Reset:** belum terverifikasi (docs hanya memberi header x-ratelimit-reset-*; jam reset harian tidak dinyatakan pada halaman yang dicek) · **Credit card:** tidak untuk Free tier (payment method baru wajib saat upgrade ke Developer tier) · **Phone:** belum terverifikasi · **Signup:** ya (akun GroqCloud / API key)
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://api.groq.com/openai/v1
- **Example free models:** openai/gpt-oss-120b; openai/gpt-oss-20b; qwen/qwen3.8-27b
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://console.groq.com/docs/rate-limits, https://console.groq.com/docs/billing-faqs, https://console.groq.com/docs/openai
- **Notes:** Ambiguitas sumber: teks hasil fetch halaman rate-limits menyebut 'limits shown below are the base limits for the Developer plan' padahal tabel yang tampil memuat angka kecil di atas (tab Free/Developer tidak ter-render dalam fetch). Verifikasi ulang tab-nya di browser sebelum publish angka sebagai 'Free Plan'.

### Cerebras (Cerebras Inference)

- **Status:** trial_or_credits · **Free type:** trial/credits sekali pakai — BUKAN free tier permanen. Docs eksplisit: 'Cerebras doesn't currently offer a no-cost tier that renews automatically or a per-model always-free allowance.'
- **Limits:** $5 free credits untuk akun baru setelah verified payment method, kedaluwarsa 30 hari setelah diberikan, berlaku semua public models. Rate limit Free Trial per organization: inkling-2-small 15 RPM / 30K uncached TPM / 150K total TPM / 1M TPH / 1M TPD; gpt-oss-120b 5 RPM / 30K uncached TPM / 90K total TPM / 1M TPH / 1M TPD; qwen-3.8-27b 300 RPM / 150K uncached TPM / 750K total TPM (sementara, dari standar 450K) / TPH N/A / TPD N/A. Image: 2 per request, 10 MiB total payload.
- **Reset:** Tidak ada reset tetap: token bucket, kapasitas refill terus-menerus (continuous replenishment). Credits kedaluwarsa 30 hari. · **Credit card:** verified payment method wajib untuk mengaktifkan credits/API (docs tidak membatasi hanya kartu kredit pada halaman yang dicek); tanpa itu Playground/API inactive · **Phone:** belum terverifikasi · **Signup:** ya
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://api.cerebras.ai/v1
- **Example free models:** gpt-oss-120b; qwen-3.8-27b; inkling-2-small
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://inference-docs.cerebras.ai/support/rate-limits, https://inference-docs.cerebras.ai/resources/openai
- **Notes:** Model contoh adalah model yang bisa diakses selama trial credits, bukan gratis permanen. Setelah credits habis/kedaluwarsa akses berhenti sampai beli credits.

### Mistral AI (Mistral Studio / La Plateforme)

- **Status:** no_free_tier · **Free type:** tidak ada free API tier per tanggal cek — Free mode hanya monthly allowance untuk mencoba Vibe dan Studio, 'but no API usage'
- **Limits:** API gratis: 0. API key bisa dibuat di Studio, tetapi model requests (mis. chat completions) gagal HTTP 402 code 2314 sampai pay-as-you-go prepaid credits diaktifkan atau pindah ke Pro/Max/Team. Rate limit API berbayar per model: tokens per minute + requests per second, angka organisasi di Admin Panel > API > Rate limits.
- **Reset:** tidak berlaku untuk API gratis (tidak ada allowance API); included monthly usage plan berbayar renew tiap bulan · **Credit card:** Free mode: no credit card required (glossary docs), tetapi itu tidak memberi akses API; API memerlukan billing activation/pay-as-you-go atau plan berbayar · **Phone:** belum terverifikasi · **Signup:** ya untuk akun/Free mode; tetap tidak membuka API gratis
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://api.mistral.ai/openai/v1
- **Example free models:** 
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.mistral.ai/admin/billing-usage/usage-limits, https://docs.mistral.ai/resources/glossary, https://docs.mistral.ai/inference/conversations/chat-completion
- **Notes:** Endpoint OpenAI-compatible resmi berstatus public preview di https://api.mistral.ai/openai/v1 (native: https://api.mistral.ai/v1). Jangan daftarkan Mistral sebagai free API; Experiment/free API lama tidak terbukti di docs saat ini.

### OpenRouter (free models)

- **Status:** active_free · **Free type:** free tier permanen untuk model varian :free (rate-limited), bukan credits sekali pakai
- **Limits:** Model ID berakhiran :free: 20 requests per minute; 50 requests per day bila total credits yang pernah dibeli <10; 1000 requests per day bila >=10 credits (1 credit = $1 USD; ceiling tinggi diberikan mulai 9 credits untuk rounding/fees).
- **Reset:** Counter harian per UTC day (free_model_daily_requests: requests recorded so far in the current UTC day); jam reset eksplisit untuk free-model cap tidak dinyatakan selain basis UTC day pada halaman yang dicek · **Credit card:** tidak untuk 50/hari (tier <10 credits purchased); naik ke 1000/hari memerlukan pembelian credits · **Phone:** belum terverifikasi · **Signup:** ya (akun + API key)
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://openrouter.ai/api/v1
- **Example free models:** openrouter/free
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Data: prompt/completion tidak di-log secara default ('zero logging' kecuali opt-in); OpenRouter menyatakan bekerja dengan provider agar prompt/completion tidak di-log/dipakai training, provider yang log/tidak terkonfirmasi tidak di-route kecuali model training toggle dinyalakan. Izin komersial spesifik per model/provider: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://openrouter.ai/docs/api_reference/limits.md, https://openrouter.ai/docs/faq.md, https://openrouter.ai/openrouter/free:free
- **Notes:** openrouter/free adalah router yang memilih free models; daftar model :free berubah, jadi jangan bekukan daftar model tanpa cek katalog saat publish.

### Hugging Face Inference (Inference Providers)

- **Status:** no_free_tier · **Free type:** tidak ada free credits untuk Free users per tanggal cek — pay-as-you-go / beli credits / upgrade PRO
- **Limits:** Included monthly credits: Free Users = None (extra usage: yes, credits purchase required); PRO Users $2.00/bulan; Team/Enterprise $2.00 per seat/bulan. Jadi allowance API gratis akun Free = $0 menurut pricing docs saat ini.
- **Reset:** Credits PRO/Team/Enterprise dikreditkan tiap bulan; untuk Free tidak berlaku karena tidak ada credits · **Credit card:** belum terverifikasi untuk signup; penggunaan Inference Providers sebagai Free user memerlukan pembelian credits · **Phone:** belum terverifikasi · **Signup:** ya (akun + token) untuk memakai router; signup saja tidak memberi credits
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://router.huggingface.co/v1
- **Example free models:** 
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://huggingface.co/docs/inference-providers/en/pricing, https://huggingface.co/docs/inference-providers/index.md
- **Notes:** Angka lama $0.10/bulan untuk Free yang beredar di forum/blog TIDAK dipakai: pricing docs resmi yang dicek menyatakan Free Users None. hf-inference pun berbayar setelah included credits (bila ada).

### Cloudflare Workers AI

- **Status:** active_free · **Free type:** free tier permanen berupa alokasi harian (Workers Free), bukan trial sekali pakai
- **Limits:** 10,000 Neurons per day at no charge (Workers Free dan juga alokasi gratis yang sama di Workers Paid; di atas itu Workers Paid $0.011/1,000 Neurons, Workers Free harus upgrade). Neurons = ukuran GPU compute; konsumsi per model berbeda (mis. @cf/meta/llama-3.1-8b-instruct-fp8-fast 4119 neurons/M input tokens, 34868 neurons/M output tokens).
- **Reset:** All limits reset daily at 00:00 UTC · **Credit card:** belum terverifikasi (pricing docs tidak menyatakan syarat kartu untuk Workers Free pada halaman yang dicek) · **Phone:** belum terverifikasi · **Signup:** ya (akun Cloudflare + API token/account ID untuk REST API)
- **OpenAI-compatible:** True · **Anthropic-compatible:** not verified · **Base URL:** https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1
- **Example free models:** @cf/meta/llama-3.1-8b-instruct; @cf/meta/llama-3.3-70b-instruct-fp8-fast; @cf/openai/gpt-oss-20b
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://developers.cloudflare.com/workers-ai/platform/pricing/, https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility
- **Notes:** Model contoh mengonsumsi alokasi Neurons harian; sebagian model frontier bisa mensyaratkan Workers Paid/prepaid credits (docs errors/pricing), jadi label 'gratis' selalu terikat alokasi 10.000 Neurons/hari, bukan unlimited per model.

### GitHub Models

- **Status:** retired · **Free type:** sudah retired — tidak ada free tier/API lagi per tanggal cek
- **Limits:** Tidak ada: sejak 30 Juli 2026 playground, model catalog, inference API, dan BYOK 'no longer available to any customer, including existing customers with active usage'. Limit prototyping historis tidak dicantumkan sebagai limit aktif.
- **Reset:** tidak berlaku (layanan retired) · **Credit card:** tidak berlaku (layanan retired) · **Phone:** tidak berlaku (layanan retired) · **Signup:** tidak berlaku — signup tidak membuka layanan yang sudah retired
- **OpenAI-compatible:** False · **Anthropic-compatible:** not verified · **Base URL:** None
- **Example free models:** 
- **Indonesia:** belum terverifikasi (layanan retired untuk semua customer menurut changelog)
- **Commercial use / training data:** tidak berlaku (layanan retired)
- **Checked:** 2026-12-30 · **Primary sources:** https://blog.github.com/changelog/2026-07-30-github-models-is-now-retired/
- **Notes:** Jangan masukkan GitHub Models ke daftar free API aktif. GitHub mengarahkan kebutuhan model access ke Microsoft Foundry dan workflow di GitHub ke Copilot.

### Cohere

- **Status:** trial_or_credits · **Free type:** trial key
- **Limits:** Trial keys limited to 1,000 API calls a month; Chat 20 req/min per model; Embed 2,000 inputs/min; Embed (Images) 5 inputs/min; Rerank 10 req/min; Tokenize 100 req/min; Audio Transcriptions 20 req/min, 1,000 req/month
- **Reset:** per bulan untuk cap 1.000 calls; tanggal/jam reset persis tidak dinyatakan di sumber primer yang dicek · **Credit card:** belum terverifikasi dari sumber primer yang dicek; trial key otomatis dibuat saat akun dibuat menurut halaman pricing · **Phone:** belum terverifikasi · **Signup:** Buat akun Cohere; trial API key otomatis dibuat, atau buat trial key di API keys page dashboard
- **OpenAI-compatible:** True · **Anthropic-compatible:** belum terverifikasi · **Base URL:** https://api.cohere.ai/compatibility/v1
- **Example free models:** Command A+; Command A; Command R+; Command R; Command R7B; North Mini Code
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Trial key tidak diizinkan untuk production atau commercial purposes menurut halaman pricing resmi Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.cohere.com/docs/rate-limits, https://cohere.com/pricing, https://docs.cohere.com/docs/compatibility-api
- **Notes:** Evaluation key gratis dengan limit production hanya diberikan Cohere via sales, bukan self-serve umum.

### SambaNova (SambaCloud)

- **Status:** no_free_tier · **Free type:** no free tier as of check date
- **Limits:** Developer Tier untuk semua akun: perlu linked payment method dan purchased credits; tanpa payment method / credits habis return HTTP 402 PAYMENT_METHOD_REQUIRED; Developer Tier 20M tokens/day across all models; gpt-oss-120b 60 RPM / 12,000 RPD; gemma-4-31B-it 60 RPM / 12,000 RPD
- **Reset:** RPM/RPD/TPD; jam reset persis tidak dinyatakan, header x-ratelimit-reset-* menunjukkan waktu reset · **Credit card:** payment method wajib ditautkan dan credits dibeli untuk memanggil API menurut docs per update 2026-12-28 · **Phone:** belum terverifikasi · **Signup:** Akun SambaCloud lalu Billing page untuk link payment method dan beli credits
- **OpenAI-compatible:** True · **Anthropic-compatible:** belum terverifikasi · **Base URL:** https://api.sambanova.ai/v1
- **Example free models:** gpt-oss-120b; gemma-4-31B-it
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Semua model SambaCloud adalah Preview: evaluation purposes and developer experimentation only, should not be used in production environments Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.sambanova.ai/docs/en/models/rate-limits, https://docs.sambanova.ai/docs/en/integrations/n8n
- **Notes:** Klaim free tier lama (20 RPD dll) TIDAK dipakai: docs resmi updated 2026-12-28T18:37:46.999Z menyatakan Developer Tier untuk semua akun dan 402 tanpa payment/credits.

### Together AI

- **Status:** no_free_tier · **Free type:** no free signup credits
- **Limits:** New organizations don't receive free credits when they sign up; Limited tier sampai first credit purchase at least $15: tidak bisa run inference (402), create API keys, invite members, playground, dedicated endpoints, upload models; setelah pembelian pertama top-up $5-$50,000; credits don't expire; balance $0 return 402
- **Reset:** tidak berlaku; prepaid credits tidak kedaluwarsa menurut docs · **Credit card:** pembelian kredit pertama minimal $15 wajib untuk membuka inference/API key; metode kartu persis belum diverifikasi di halaman ini · **Phone:** belum terverifikasi · **Signup:** Buat organisasi Together AI, beli kredit pertama minimal $15, lalu buat API key
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://api.together.ai/v1
- **Example free models:** zai-org/GLM-5.3; zai-org/GLM-5.3-Flash; deepseek-ai/DeepSeek-V4.1-Flash-1017
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek untuk free tier karena tidak ada free tier signup Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.together.ai/docs/administration/billing, https://docs.together.ai/docs/inference/openai-compatibility, https://docs.together.ai/docs/inference/messages-api
- **Notes:** Free credits hanya lewat program seperti Startup Accelerator dan invite-only research credits program for students; free credits tidak mengangkat Limited tier.

### Fireworks AI

- **Status:** trial_or_credits · **Free type:** one-time starter credit
- **Limits:** $1 starter credit; setelah habis tanpa payment method akun suspended sampai payment method ditambah; account-wide request limit: no payment method or no credits 10 RPM, payment method and active credits 6,000 RPM maximum
- **Reset:** tidak ada reset berkala yang dinyatakan; kredit habis = tambah payment method/credits · **Credit card:** payment method wajib untuk melanjutkan setelah $1 credit habis; syarat kartu saat signup awal belum terverifikasi dari halaman ini · **Phone:** belum terverifikasi · **Signup:** Buat akun Fireworks, buat API key, pakai $1 starter credit; tambah payment method dan credits untuk lanjut
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://api.fireworks.ai/inference/v1
- **Example free models:** accounts/fireworks/models/kimi-k3
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit, https://docs.fireworks.ai/guides/quotas_usage/account-quotas, https://docs.fireworks.ai/tools-sdks/anthropic-compatibility
- **Notes:** Masa berlaku $1 starter credit tidak dinyatakan di halaman primer yang dicek.

### DeepSeek

- **Status:** no_free_tier · **Free type:** no published free tier
- **Limits:** Berbayar per 1M tokens; expense = number of tokens x price, deducted from topped-up balance or granted balance, granted balance dipakai dulu; concurrency limit deepseek-flash 2500, deepseek-v4-pro 500; tidak ada jumlah free/granted balance untuk akun baru yang dinyatakan di halaman pricing
- **Reset:** tidak berlaku untuk free tier; off-peak half peak, peak 01:00-04:00 dan 06:00-10:00 UTC Mon-Fri excl. Chinese public holidays · **Credit card:** top-up balance diperlukan bila tidak ada granted balance; metode pembayaran persis belum terverifikasi dari halaman pricing · **Phone:** belum terverifikasi · **Signup:** Buat akun di platform DeepSeek, buat API key, top up balance
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://api.deepseek.com
- **Example free models:** deepseek-flash; deepseek-v4-pro
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://api-docs.deepseek.com/quick_start/pricing
- **Notes:** Granted balance disebut sebagai bucket deduksi, tetapi jumlah/penerima/validitas untuk signup baru tidak dinyatakan; jangan ditulis sebagai free credit pasti.

### Alibaba Qwen / DashScope (Model Studio)

- **Status:** active_free · **Free type:** time-limited free quota per model (Singapore region)
- **Limits:** Free quotas listed apply only to Singapore region; contoh qwen4-max International 1 million tokens, qwen3.8-max International 1 million tokens; validity within 90 days from date you activate Model Studio, model is released, or application is approved (whichever is later); banyak model lain None/No free quota, mis. qwen3.7-max None, qwen3.7-plus No free quota
- **Reset:** tidak reset berkala; kuota berlaku dalam 90 hari sesuai ketentuan di atas · **Credit card:** belum terverifikasi dari sumber primer yang dicek; aktivasi Model Studio diperlukan · **Phone:** belum terverifikasi · **Signup:** Akun Alibaba Cloud, aktifkan Model Studio region Singapore, buat API key region yang sama
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://dashscope-intl.aliyuncs.com/compatible-mode/v1
- **Example free models:** qwen4-max; qwen3.8-max
- **Indonesia:** belum terverifikasi; free quota yang terbukti hanya untuk region Singapore, bukan bukti ketersediaan/eligibilitas Indonesia
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://www.alibabacloud.com/help/en/model-studio/model-pricing, https://www.alibabacloud.com/help/en/model-studio/base-url
- **Notes:** Free quota per model, bukan jatah akun universal; cek kolom Free quota tiap model dan scope International vs Global (baris Global qwen4-max/qwen3.8-max tidak menampilkan free quota).

### Zhipu GLM (Z.AI)

- **Status:** active_free · **Free type:** specific models priced Free
- **Limits:** GLM-4.7-Flash Free/Free/Free/Free (input/cached input/cached storage/output per 1M tokens); GLM-4.5-Flash Free; GLM-4.6V-Flash Free; rate limit/concurrency untuk model free tersebut tidak dinyatakan di halaman pricing yang dicek
- **Reset:** tidak dinyatakan di sumber primer yang dicek · **Credit card:** belum terverifikasi · **Phone:** belum terverifikasi · **Signup:** Buat akun Z.AI dan API key standard model API; jangan pakai endpoint Coding Plan untuk standard API
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://api.z.ai/api/paas/v4
- **Example free models:** GLM-4.7-Flash; GLM-4.5-Flash; GLM-4.6V-Flash
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://docs.z.ai/guides/overview/pricing, https://docs.z.ai/devpack/notice/api-key-management
- **Notes:** Halaman pricing updated 2026-12-02. Endpoint standard API adalah /api/paas/v4; /api/coding/paas/v4 adalah Coding Plan dan billing-nya berbeda.

### Moonshot / Kimi

- **Status:** no_free_tier · **Free type:** no free tier; voucher only after top-up
- **Limits:** Minimum recharge $1 required to start using the API; when cumulative recharge reaches $5, you receive a $5 voucher; vouchers do not count towards cumulative recharge total; rate limits berdasarkan cumulative recharge
- **Reset:** tidak berlaku; validitas voucher tidak dinyatakan di halaman limits yang dicek · **Credit card:** recharge minimal $1 wajib; metode pembayaran persis belum terverifikasi dari halaman limits · **Phone:** belum terverifikasi · **Signup:** Sign in Kimi API Platform, recharge minimal $1, buat API key
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://api.moonshot.ai/v1
- **Example free models:** kimi-k3.1-pro; kimi-k3
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://platform.kimi.ai/docs/pricing/limits, https://platform.kimi.ai/docs/api/overview
- **Notes:** Voucher $5 bukan free tier: hanya setelah cumulative recharge mencapai $5.

### NVIDIA NIM (build.nvidia.com)

- **Status:** active_free · **Free type:** free to prototype, rate-limited
- **Limits:** All models on build.nvidia.com are free to prototype with; free tier up to 40 requests per minute (RPM) for most models, with no per-token billing; personal rate limit shown in dashboard
- **Reset:** per menit untuk RPM; cap harian/total kredit tidak dinyatakan di halaman primer yang dicek · **Credit card:** belum terverifikasi dari halaman primer yang dicek; create and verify account required to unlock full access · **Phone:** belum terverifikasi · **Signup:** Create and verify account di build.nvidia.com, generate API key dari model page/settings
- **OpenAI-compatible:** True · **Anthropic-compatible:** belum terverifikasi · **Base URL:** https://integrate.api.nvidia.com/v1
- **Example free models:** deepseek-ai/deepseek-v4-flash; deepseek-ai/deepseek-v4-pro
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: Free untuk prototyping menurut FAQ resmi; izin production/komersial belum terverifikasi dari halaman yang dicek, setelah rate limit diarahkan ke partner endpoints/deploy NIM locally Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://build.nvidia.com/ibm, https://docs.api.nvidia.com/nim/reference/llm-apis
- **Notes:** Halaman build.nvidia.com yang ter-fetch ter-crawl 2026-11-14; angka 40 RPM adalah up to/for most models, bukan jaminan semua model/akun. Jangan tulis kredit 1.000/5.000 tanpa sumber primer.

### Pollinations

- **Status:** active_free · **Free type:** zero-price models with positive-balance requirement; classic image endpoint without account
- **Limits:** Model free=true require positive Quest or paid balance that API key can use; free requests do not reserve/deduct credit except safety checks with safe; all zero-price models share 20 requests/minute per account (regain 1 slot every 3 seconds) dan 2,000 requests per rolling 24 hours per account, individual models can have lower rates; Free API Classic image: no key/no sign-in/no payment, 1 image per 45 seconds per IP, max fit 768x768, sana model
- **Reset:** rolling 24 hours, no midnight reset; tiap request dihitung tepat 24 jam · **Credit card:** Classic image tanpa payment; model free API perlu positive Quest atau paid balance, syarat kartu untuk memperoleh balance belum terverifikasi · **Phone:** belum terverifikasi · **Signup:** Classic image tanpa akun; API model free perlu akun/API key dengan positive Quest atau paid balance
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://gen.pollinations.ai/v1
- **Example free models:** sana (Free API Classic image); model zero-price di GET /models?free=true (daftar berubah, cek katalog live)
- **Indonesia:** belum terverifikasi
- **Commercial use / training data:** Commercial: belum terverifikasi dari sumber primer yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://gen.pollinations.ai/docs/llm.txt?section=api, https://gen.pollinations.ai/docs/tag/quests
- **Notes:** Jangan tulis tanpa syarat: zero-price bukan berarti balance nol bisa jalan; positive Quest/paid balance wajib untuk model free=true.

### SUPERTOKEN

- **Status:** active_free · **Free type:** free tier for registered accounts, shared daily quota
- **Limits:** Free Tier limited to 200 million tokens per day across all users (shared, not per account), resets 00:00 UTC (07:00 WIB); shared public API key retired, wajib sign in dan pakai personal API key dari dashboard; RPM free tier tidak dinyatakan di halaman free live yang dicek (belum terverifikasi, jangan karang)
- **Reset:** harian 00:00 UTC / 07:00 WIB · **Credit card:** tidak perlu kartu kredit menurut homepage live; free tier perlu akun terdaftar · **Phone:** belum terverifikasi; login Google atau Telegram tanpa kata sandi menurut homepage live · **Signup:** Masuk dengan Google atau Telegram, buat personal API key di dashboard, pakai model free tier
- **OpenAI-compatible:** True · **Anthropic-compatible:** True · **Base URL:** https://std.ai.id/v1
- **Example free models:** supertoken/DeepSeek-V4-Flash-0731; supertoken/GLM-5.3-Flash; supertoken/MiniMax-M2.7; supertoken/deepseek-v4.1-flash
- **Indonesia:** terbukti resmi untuk developer Indonesia: marketplace untuk developer Indonesia, harga rupiah, QRIS, reset WIB
- **Commercial use / training data:** Commercial: belum terverifikasi dari halaman free/pricing live yang dicek Training: belum terverifikasi
- **Checked:** 2026-12-30 · **Primary sources:** https://std.ai.id/en/free/, https://std.ai.id/en/pricing/, https://std.ai.id/
- **Notes:** Tidak ada API key yang disalin. Halaman free menyatakan Last verified: 2026-12-30. 429 di free tier berarti model tidak/belum masuk free tier menurut halaman tersebut.

## How this dataset is verified

1. Only primary sources: provider documentation, pricing pages, and official changelogs. Blog posts and other lists are never evidence.
2. Limits are quoted as published, with reset windows and per-model or per-organization scope where stated.
3. Permanent free tiers, trial credits, and dead free tiers are separate categories; a trial is never relabelled as a free tier.
4. Unproven facts are marked not verified. Indonesia availability, phone requirements, commercial use, and training-data policy are the most commonly unproven fields.
5. Changes are recorded in [CHANGELOG.md](CHANGELOG.md) with dates. Re-verification target: weekly for active free tiers.

## FAQ

**What is the best free LLM API?** There is no single best; it depends on your constraint. For a permanent free tier with an OpenAI-compatible endpoint, start from the first table and compare daily limits and reset times. For coding agents, daily request caps matter more than token caps.

**Which free AI APIs need no credit card?** Check the Card column per provider; requirements change often and several former no-card free tiers now gate credits behind a verified payment method.

**Is there a free ChatGPT or Claude API?** No. OpenAI and Anthropic do not offer a general free API tier; free access to their models comes through aggregators' free model variants or prepaid gateways, which is why they are not listed as free providers here.

**Can I use free tiers commercially?** Only where the provider's terms allow it. Trial keys in particular often forbid production and commercial use; each entry records what the official source states.

**Why do other lists show different limits?** Free tiers change frequently and many lists copy each other. Every number here is dated 2026-12-30 and linked to its primary source so you can check it yourself.

## Contributing

Corrections with primary-source links are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Affiliate and referral links are stripped to clean official URLs.

## License

Dataset and documentation: [CC0 1.0](LICENSE) — copy, quote, and build on it freely; attribution appreciated. Provider names and trademarks belong to their owners.
