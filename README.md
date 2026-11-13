**English** | [日本語](README.ja.md)

# Claude Provider

Lets AI Chat talk to Claude through Anthropic's API. Install it together with AI Chat; it does nothing on its own.

## What it does

- Adds "Claude (Anthropic)" to the provider list in AI Chat
- Shows answers as they arrive (streaming)
- Lets Claude use AI Chat's tools to search and edit your library
- Sends attached thumbnails as images, so Claude can look at them

## How to use

1. Get an API key from Anthropic.
2. Enter it in "API key" under Settings → Extension → Claude Provider and save.
3. In AI Chat, choose "Claude (Anthropic)" as the provider.

## Settings

Change these under Settings → Extension → Claude Provider. The labels are shown in Japanese.

| Setting | What it controls | Default |
|---|---|---|
| API key (API キー（Anthropic）) | Your Anthropic API key. Shown masked | Empty |
| Default model (既定のモデル) | The model AI Chat uses unless you pick another in the panel. The list is fetched after you save the API key; ↻ fetches it again, ✎ lets you type a model ID | `claude-opus-5-5` |
| Max output tokens (最大出力トークン数（max_tokens）) | The longest answer Claude may write at once | 16000 |
| Base URL (ベース URL) | Change only to use an Anthropic-compatible gateway or proxy | `https://api.anthropic.com` |
| anthropic-version header (anthropic-version ヘッダー) | The API version sent with each request | `2026-10-21` |

The instructions sent to the AI (system prompt) are not set here. They are shared by all providers and set in AI Chat.

## Good to know

- The API key is stored in the OS credential store. WhiteCanvas itself keeps only a placeholder.
- Your messages and what AI Chat reads from your library are sent to Anthropic (or to the base URL you set). Usage is billed by Anthropic.
- A model you pick in the AI Chat panel is remembered there and takes priority over "Default model".

## Source

Start with `manifest.json` and `plugins/main.js`.
