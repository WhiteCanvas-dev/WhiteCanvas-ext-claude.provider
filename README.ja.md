[English](README.md) | **日本語**

# Claude Provider

AI Chat から、Anthropic の API を通して Claude と話せるようにします。AI Chat と一緒に入れて使います。これだけでは何もしません。

## できること

- AI Chat のプロバイダーの一覧に「Claude (Anthropic)」を加える
- 答えを届いた分から順に出す（ストリーミング）
- Claude が AI Chat のツールを使って、ライブラリを検索・編集できるようにする
- 添付したサムネイルを画像として送り、Claude に見せる

## 使い方

1. Anthropic で API キーを取ります。
2. 設定 → Extension → Claude Provider の「API キー（Anthropic）」に入れて保存します。
3. AI Chat で、プロバイダーに「Claude (Anthropic)」を選びます。

## 設定

設定 → Extension → Claude Provider で変えられます。

| 項目 | 内容 | 既定 |
|---|---|---|
| API キー（Anthropic） | Anthropic の API キー。伏せ字で表示します | 空 |
| 既定のモデル | パネルで選び直さないときに AI Chat が使うモデル。API キーを保存すると一覧を取ります。↻ で取り直し、✎ でモデル ID を手で入力できます | `claude-opus-5-5` |
| 最大出力トークン数（max_tokens） | 1 回の答えの長さの上限 | 16000 |
| ベース URL | Anthropic 互換のゲートウェイやプロキシを使うときだけ変えます | `https://api.anthropic.com` |
| anthropic-version ヘッダー | 送るときに付ける API の版 | `2026-10-21` |

AI に渡す指示（システムプロンプト）は、ここでは決めません。全プロバイダーで共通で、AI Chat の設定で決めます。

## 知っておくとよいこと

- API キーは OS の資格情報ストアに保存します。WhiteCanvas の中には目印だけを残します。
- 送った文と、AI Chat がライブラリから読んだ内容は、Anthropic（またはベース URL で決めた先）に送られます。料金は Anthropic から請求されます。
- AI Chat のパネルで選んだモデルはパネル側に記憶され、「既定のモデル」より優先されます。

## ソース

入口は `manifest.json` と `plugins/main.js` です。
