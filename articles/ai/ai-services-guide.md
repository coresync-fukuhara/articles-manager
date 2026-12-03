<!--
title:   同じモデルでも別物？AIサービスを選ぶ前に見る4つの軸
tags:    AI,生成AI,ChatGPT,Claude,Gemini
private: true
-->
# 同じモデルでも別物？AIサービスを選ぶ前に見る4つの軸

## TL;DR

- **サービス ＝ モデル ＋ 周辺機能**（Web 検索・ファイル読み込み・記憶・安全対策など）
- **提供の形は主に4種類**：アプリ（Web・スマホ・デスクトップ） ／ API ／ CLI ／ 他製品への組み込み
- **料金は月額プラン／API の従量課金が基本**。クレジットは超過分の追加購入などの形で使われる
- **選ぶ軸は4つ**：用途 ／ 使う場所 ／ 予算 ／ データの扱い。仕事で使うなら、**データの扱いを先に確認**する。学習への利用はサービス・プランごとに違う。無料枠・個人向けは設定を確認し、法人・有料 API は規約を確認する
- **モデル名・料金・設定は変化が速い**ので、各社の公式ページを起点にする

## はじめに

<!-- TODO: 記事1の公開URLが決まったら、「前回の記事（概念編）」にリンクを付ける -->
前回の記事（概念編）では、AI・生成AI・モデルの関係を整理しました。この記事はその続きで、**「モデルの上に作られたサービス」をどう見分け、どう選ぶか**を扱います。

AI入門シリーズの2本目です。

:::note info
モデル名や提供状況は変化がとても速いため、この記事は **2026年11〜12月に確認した公式情報** で書いています。表の「－」は、公式ページで確認できなかった項目です（「ない」という意味ではありません）。
:::

前回の復習：大量のデータで学習した「モデル」の上に、ChatGPT・Claude・Gemini などの「サービス」が作られています。今回はこの「**サービス**」の中身を見ていきます。

この記事は、サービスの中身、提供の形、料金の仕組み、選ぶ軸（とくにデータの扱い）、各社と対応表、用途別の選び方の順で進みます。

## 1. サービス ＝ モデル ＋ 周辺機能

私たちが普段触っているのはモデルそのものではなく、モデルに**周辺機能**を足した「サービス」です。

```mermaid
flowchart TB
    subgraph SV["サービス"]
        M["モデル<br/>(文章を生成する本体)"]
        F1["Web検索"]
        F2["ファイル読み込み"]
        F3["外部ツール連携"]
        F4["記憶(メモリ)"]
        F5["安全対策"]
    end
    M --- F1
    M --- F2
    M --- F3
    M --- F4
    M --- F5
```

同じモデルでも、周辺機能が違えば別の使い心地になります。逆に、同じ会社のサービスでも、プランによって選べるモデルが違うことがあります。

## 2. 提供の形：アプリ・API・CLI・組み込み

同じモデルでも、届け方はいくつかあります。

| 形 | 例 | 向いている人 |
|---|---|---|
| Webアプリ／スマホアプリ | ChatGPT, Claude, Gemini | まず試したい人 |
| デスクトップアプリ | 各社のデスクトップ版 | 作業中のPCで使いたい人 |
| API | 各社のAPI | 自分のプログラムに組み込みたい人 |
| CLI（ターミナル） | Claude Code, Codex, Gemini CLI | 開発作業で使いたい人 |
| 他製品への組み込み | Microsoft 365 Copilot, GitHub Copilot | 普段のアプリの中で使いたい人 |

「Copilot」は名前が似ていますが、Microsoft 365 Copilot（Office 内）と GitHub Copilot（開発ツール内）は別のサービスです。

## 3. 料金の仕組み

金額は頻繁に変わるため、ここでは**仕組み**だけを説明します。金額やプラン名は、各社の公式料金ページで確認してください。

- **月額プラン**：Free → 有料の個人プラン → チーム／法人プラン、と段階的に分かれます。上位プランほど利用上限が大きくなります。
- **API従量課金**：入力と出力のトークン（AI が文章を扱う細かい単位）の量で課金されます。モデルごとに単価が異なります。
- **クレジット制**：上限を超えたときに追加購入する形などで使われます。

各社が、この3種類のうちどれに対応しているかを表にまとめます。

| サービス | 月額プラン | API従量課金 | クレジット |
|---|---|---|---|
| Claude | ○ | ○ | ○ |
| ChatGPT | ○ | ○ | ○ |
| Gemini | ○ | ○ | ○ |
| Grok | ○ | ○ | － |
| Microsoft Copilot | ○ | － | ○ |
| Perplexity | ○ | ○ | ○ |

クレジットの使い道は会社ごとに違います。

:::note warn
「API従量課金」と「チャットアプリの月額プラン」は**別の契約**であることが多いです。アプリの有料プランに入っても、APIが使い放題になるわけではありません（一部プランに月次のAPIクレジットが付くものはあります）。
:::

## 4. 選ぶ軸

サービスを選ぶ軸は、次の4つです。

```mermaid
flowchart LR
    Q["選ぶ軸"] --> A["① 何をしたいか<br/>(チャット/コーディング/PC操作)"]
    Q --> B["② どこで使うか<br/>(アプリ/API/既存ツール内)"]
    Q --> C["③ いくらかけるか<br/>(月額/従量)"]
    Q --> D["④ データをどう扱うか<br/>(学習への利用・保存)"]
```

①〜③は好みや予算で決まりますが、**④データの扱い**は仕事で使うなら必ず確認が必要です。次の節で詳しく見ます。

### 4-1. データの扱い（公式情報で確認）

見るポイントは3つです。

1. 入力した内容が**モデルの学習に使われるか**（既定でオンか、オフにできるか）
2. **個人向け**と**法人・API**で扱いが違うか
3. 履歴の**保存期間**など（表の下の箇条書きで補足します）

```mermaid
flowchart TB
    I["入力した内容"] --> K{"個人向け？<br/>法人・API？"}
    K -->|個人向け| C["学習に使われる可能性<br/>→ 設定でオフにできるか確認"]
    K -->|法人・API| B["学習に使わない方針が多い<br/>→ 契約・規約を確認"]
```

| サービス | 個人向け | 法人・API |
|---|---|---|
| **ChatGPT** | 設定で学習への利用を管理 | 法人・APIは別の扱い |
| **Claude** | 自分で選ぶ（設定の Privacy） | 商用は学習に使わない |
| **Gemini** | アプリは Keep Activity で管理 | API は無料枠のみ使われうる |
| **Grok** | 学習に使われる前提 | 学習しない方針（例外あり） |
| **Microsoft Copilot** | 新版は学習に使わない | M365 Copilot は学習に使わない |
| **Perplexity** | 履歴の保存が既定でオン | Enterprise は学習に使わない |

細かい内容は、サービスごとに次のとおりです。

- **ChatGPT**：個人向けは設定で学習への利用を管理でき、法人・API は別の扱いです。
- **Claude**：設定は Settings > Privacy の「Help improve Claude」で、新規登録時または利用再開時に自分で選ぶ形です。後から変更できます（Anthropic 公式発表）。学習に使うことを許可すると保持は最大5年、許可しないと30日です。シークレットチャットは学習に使われません。
- **Gemini**：アプリは「Keep Activity」設定で管理します。API は無料枠ではプロンプトと応答が製品改善に使われる可能性があり、有料では使われません。EEA（欧州経済領域）・スイス・英国は、無料枠にも有料の条件が適用されます。
- **Grok**：個人向けは設定「Improve the model」で無効化でき、Private Chat は学習に使われません。個人向け FAQ の更新日は2025年5月12日と古いので、最新の設定画面で確認してください。法人・企業のデータ（入力と出力）は学習に使わないと Enterprise FAQ に記載がありますが、「無料クレジットと引き換えに学習利用を許可する場合がある」とも書かれています。API は、明示的な許可なしに学習しないと公式ドキュメントに記載があります。
- **Microsoft Copilot**：新版アプリ（2026年8月18日以降）は、公式の履歴の説明ページで、プロンプト・回答・ファイルの内容を基盤モデル（さまざまな用途の土台になる大きなモデル）の学習に使わないと記載されています。学習の ON/OFF 設定と会話履歴の保持期間は、新版の公式ページに記載が見当たりません。旧版アプリは「Training on conversation activity」などの設定で無効化でき、履歴は18か月保持されます（旧版の公式記事）。Microsoft 365 Copilot は学習に使わない旨を確認しています。
- **Perplexity**：「AI data retention」設定が既定でオン（無料/Pro/Max）で、オフにしても過去分は削除されません。Enterprise は学習に使わず、アップロードファイルは7日保持されます。

:::note warn
- **無料枠・個人向けでは、機密情報や個人情報を入れない**のが基本です。Gemini API の規約でも、無料枠に機密情報を送らないよう明記されています。
- 保存期間の日数などの細かい内容は、各社の公式ページで最終確認してください。
:::

## 5. 各社のサービスと対応表

### 5-1. 各社の紹介

| 会社 | サービス | 主なモデル名 |
|---|---|---|
| OpenAI | ChatGPT | GPT-6.2 Astra / GPT-6.2 Sol（ほかに GPT-6.1 Terra など） |
| Anthropic | Claude | Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 |
| Google | Gemini | Gemini 4（Carbon／Neon／Hydrogen。Argon は初代） |
| xAI | Grok | grok-4.7 |
| Microsoft | Microsoft Copilot（Word・Teams などの業務向け） | OpenAI と Anthropic のモデルを利用 |
| Microsoft（GitHub） | GitHub Copilot（開発向け） | 複数社のモデルから選べる |
| Perplexity | Perplexity | 複数社のモデルから選べる |

:::note warn
名前は公式ページに載っていたものだけです。モデル名は数週間で入れ替わるので、参考欄の公式の一覧を見てください。
:::

### 5-2. 用途別の対応表（記事1の再掲）

「PC 操作」は、AI が画面を見てマウス・キーボードを操作することです。

| 会社 | チャット | コーディング | PC操作 |
|---|---|---|---|
| OpenAI | ChatGPT | Codex | Codex デスクトップ |
| Anthropic | Claude | Claude Code | Claude のデスクトップアプリ |
| Google | Gemini | Gemini CLI・Jules | Gemini Agent／Computer Use ツール |
| xAI | Grok | Grok Build | Grok Bot |
| Microsoft | Microsoft Copilot | － | Copilot Cowork |
| GitHub（Microsoft） | GitHub Copilot Chat | GitHub Copilot | GitHub Copilot computer use |
| Perplexity | Perplexity | － | Comet・Perplexity Computer |

- Codex デスクトップは macOS 先行、Claude のデスクトップアプリはベータ版（macOS・Windows）です。Gemini Agent は Web ブラウザ上の操作で、早期開発段階と公式に記載があります。Computer Use ツールは開発者向けです。Grok Bot はクラウド上の専用コンピュータを操作し、自分の PC の画面操作は公式ドキュメントに記載がありません。
- Copilot Cowork は Microsoft 365 のメール・資料・予定などを代行しますが、PC 画面全体を操作する記載は公式ページにありません。GitHub Copilot Chat は GitHub.com や IDE（開発用のエディタ）で使え、computer use はパブリックプレビュー（正式版の前に公開する試用版）です。Perplexity にコーディング専用ツールの記載はありません。

## 6. 用途別の選び方

```mermaid
flowchart TB
    S["まず何をしたい？"] --> A{"調べ物が中心？"}
    A -->|はい| R["Perplexity や<br/>検索つきの各チャット"]
    A -->|いいえ| B{"開発で使う？"}
    B -->|はい| K["Claude Code / Codex /<br/>Gemini CLI / GitHub Copilot"]
    B -->|いいえ| C{"普段のOffice/Googleで使う？"}
    C -->|Office| O["Microsoft 365 Copilot"]
    C -->|Google| G["Gemini"]
    C -->|どちらでもない| X["ChatGPT / Claude から<br/>まず無料枠で試す"]
```

- **まず試す**：ChatGPT や Claude の無料枠で、同じ質問を投げて比べるのがいちばん早いです。
- **調べ物**：出典つきの回答が特徴の Perplexity が向いています。
- **開発**：CLI 型は、普段使うエディタ・ターミナルとの相性で選びます。
- **仕事で使う**：④の「データの扱い」を最優先で確認し、仕事なら有料・法人契約を検討します。

## まとめ

- サービスは「**モデル＋周辺機能**」で、提供の形（アプリ/API/CLI/組み込み）と料金の仕組みが違う。
- 選ぶ軸は **用途・場所・予算・データの扱い**。とくに仕事なら**データの扱い**を先に確認する。
- 最新情報は変化が速いので、各社の公式ページを起点にする。

次回は、これらのサービスの上で動く **AIエージェント** を扱います。

## 参考（公式情報）

確認した公式ページです。

- OpenAI：[ChatGPT のクレジット](https://help.openai.com/en/articles/12642688)／[API モデル一覧](https://developers.openai.com/api/docs/models)／[GPT-6 Astra](https://openai.com/index/gpt-6-astra/)
- Anthropic：[料金](https://claude.com/pricing)／[消費者向け規約の更新](https://www.anthropic.com/news/updates-to-our-consumer-terms)／[消費者向けプライバシー記事](https://privacy.claude.com/en/articles/10023580)（2026年3月16日更新）
- Google：[Gemini API 料金](https://ai.google.dev/gemini-api/docs/pricing)／[AI Studio: モデルの選び方](https://aistudio.google.com/docs/choosing-a-model)／[Gemini API 追加利用規約](https://ai.google.dev/gemini-api/terms)（2026年4月28日更新）／[Gemini アプリのプラン](https://gemini.google/subscriptions/)
- xAI：[Models](https://docs.x.ai/docs/models)／[FAQ](https://x.ai/legal/faq)（2025年5月12日更新）／[Enterprise FAQ](https://x.ai/legal/enterprise/faq)／[API のセキュリティ FAQ](https://docs.x.ai/developers/faq/security.md)
- Microsoft：[Anthropic モデル（Microsoft Learn）](https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor)／[Copilot の履歴と学習（新版）](https://support.microsoft.com/en-us/privacy/microsoft-copilot/activity-history)／[Copilot プライバシー設定（旧版アプリ向け）](https://support.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-privacy-controls)／[Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/)
- GitHub：[Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- Perplexity：[クレジットの仕組み](https://www.perplexity.ai/help-center/en/articles/13838041-how-credits-work-on-perplexity)／[使えるモデル](https://perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription)／[データ収集](https://intercom.help/perplexity-ai/en/articles/11564572-data-collection-at-perplexity)／[Agent API のモデルと料金](https://docs.perplexity.ai/docs/agent-api/models.md)
