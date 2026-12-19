# LLM

AI chat for Android that runs on the device. 50 built-in cards, models larger than free memory, local API server. Offline, no account, no telemetry. Proprietary.

Version 0.43.0 · Android (arm64) · Proprietary · active

## Download

https://github.com/eVersor-HN/LLM/releases/download/v0.43.0/LLM-0.43.0-arm64.apk

1. Download the APK.
2. Verify the hash (see Verify).
3. Allow installation from the browser or file manager if Android asks.
4. Open the app, import a model file (GGUF), start a chat.

Updating: 0.14.2 and newer install over the existing app and keep all chats. Older versions must be uninstalled once; the signing key changed in 0.14.2.

## Verify

```
LLM-0.43.0-arm64.apk
405ba7b90777c31877712949e1c4ad5cc9d4f2c37332615e0ade243301788b26
```

```
Windows: Get-FileHash .\LLM-0.43.0-arm64.apk -Algorithm SHA256
Linux:   sha256sum LLM-0.43.0-arm64.apk
macOS:   shasum -a 256 LLM-0.43.0-arm64.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

## Features

### Chat
- Chat history stored on the device.
- Side panel with sampler presets, own presets, sampler values, context and MoE switches.
- Long replies continue automatically instead of stopping at the output limit.
- Markdown rendering including tables.
- Four effort levels above the message box: Fast, Normal, Thorough, Maximum. Each shows its maximum duration on the loaded model.
- Thinking budget enforced by the app; reasoning ends when the budget is spent.

### Cards
- 50 built-in cards in six groups: Urban survival, Wilderness, Tech, Repair and build, Everyday, People.
- Cards are written to disagree where needed, not to agree with the user.
- Safety limits per card: foraging never confirms a plant as edible, first aid and symptoms name the point to call emergency services, electrical work names what requires an electrician.
- Import of own cards, kept in a separate section.
- Behaviour presets from strictly safe to unrestricted, plus own presets.

### Models
- Any GGUF model file supplied by the user. Engine: llama.cpp 1.2.0.
- The empty chat lists the models; one tap loads a model.
- Mixture-of-Experts models larger than free memory run by reading experts from storage on demand.
- Multi-part models (two or three files) import as one model.
- Required free memory shown per model before loading; free memory and CPU temperature shown live.
- Measured speed (tokens per second) shown per model after use.
- One button unloads the model and frees its memory.

### Input
- Photos for models with vision support.
- PDF, Word, Excel and plain text read into the chat; the extracted text is shown before sending.
- Dictation on the device on Android 12 and newer.
- Read-aloud of replies.

### Display
- Light and dark mode, adjustable text size and spacing, high contrast, reduced motion, accent colours.
- English and German.
- Built-in help.

### Local API server
- Optional endpoint for other devices on the same network.
- Loopback only by default; LAN mode on request; bearer token always required.

### Security
- Optional app lock with PIN or fingerprint.
- Private-screen mode.
- Encrypted, password-protected backups; export at any time.

## Requirements

- Android 6.0 (API 23) or newer, arm64.
- Free memory and storage for the chosen model; the app shows the requirement before loading.
- A model file in GGUF format, supplied by the user.

## Privacy

- Network: none by default. Two optional features use the network, both off by default:
  - Web search, open webpage, crawl: sends the query text or the URL to the configured provider (built-in browser or own SearXNG). Chat history and system prompt are not sent. Every request needs approval.
  - Local API server: loopback only, LAN on request, bearer token required.
- Permissions:
  - Internet, network state — optional web tools and local API server.
  - Foreground service, wake lock — keep generating while the app is in the background or the screen is off.
  - Ignore battery optimisation — asks for the exemption so the system does not stop a reply in progress.
  - Notifications — progress notification of the foreground service.
  - Microphone — dictation, requested on first use.
- Storage: chats, cards, imported files and settings in app storage, encrypted. Model files unencrypted in app storage.
- No account, no telemetry, no analytics, no crash reporting.

## Limitations

- No model is included.
- Output is produced by the model and can be wrong. See DISCLAIMER.md.
- Speed depends on device and model file. A model much larger than free memory reads heavily from storage.
- Dense models and MoE models outside the supported families must fit into free memory; otherwise generation takes several seconds per token.
- Multi-part models do not stream experts and must fit into free memory.
- LAN mode of the local API server uses plain HTTP.
- The address filter of the web tools does not stop DNS rebinding. See SECURITY.md.
- A rooted or compromised device defeats the app lock.

## Models

GGUF files from Hugging Face. Recommended start: Qwen3-30B-A3B, quantization Q4_K_M (about 18 GB).

MoE families that run larger than free memory:
- Qwen4 MoE, Qwen3 MoE, Qwen3-Next, Qwen2 MoE, Qwen3-VL and Qwen2-VL MoE, Qwen3.5 MoE
- DeepSeek V2 to V4.1, Kimi, GLM-5, ERNIE 4.5 MoE, Granite MoE, Phi MoE
- Gemma 4 MoE
- gpt-oss (20B, 120B)
- LFM2 and LFM2.5 MoE
- Ling and Ring
- GLM-4.5, 4.6, 4.7 including Air
- OLMoE
- Llama 4 (Scout, Maverick)
- Hunyuan MoE
- dots.llm1
- MiniMax M2

Multi-part files: select all parts in the file picker (long-press the first, tap the rest). They are copied into the app.

Quantization:
- `Q4_0` — runs on the GPU path.
- `Q4_K_M`, `Q5_K_M`, `Q6_K` — CPU only. On many devices the CPU path is as fast as the GPU path.
- Settings → Device and performance shows which path the selected model uses and why.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
