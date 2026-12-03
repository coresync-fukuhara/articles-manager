<!--
title:   【AI入門②】ChatGPT・Claude・Gemini は何が違う？「サービス」の見分け方と選び方
tags:    AI,生成AI,ChatGPT,Claude,Gemini
private: true
-->
# 【AI入門②】ChatGPT・Claude・Gemini は何が違う？「サービス」の見分け方と選び方

## TL;DR

- **サービス ＝ モデル ＋ 周辺機能**（Web 検索・ファイル読み込み・記憶・安全対策など）
- **提供の形は4種類**：アプリ ／ API ／ CLI ／ 他製品への組み込み
- **料金の仕組みは3種類**：月額プラン ／ API の従量課金 ／ クレジット制（アプリの月額と API は別契約が多い）
- **選ぶ軸は4つ**：用途 ／ 使う場所 ／ 予算 ／ データの扱い。仕事で使うなら、**データの扱いを先に確認**する
- **個人向けは学習に使われる可能性があり、設定で確認**。法人・API は学習に使わない方針が多い
- モデル名・料金・設定は変化が速いので、各社の公式ページを起点にする（2026年11月13日時点）

## はじめに

<!-- TODO: 記事1の公開URLが決まったら、「前回の記事（概念編）」にリンクを付ける -->
前回の記事（概念編）では、AI・生成AI・モデルの関係を整理しました。この記事はその続きで、**「モデルの上に作られたサービス」をどう見分け、どう選ぶか**を扱います。

:::note info
モデル名や提供状況は変化がとても速いため、この記事は **2026年11月13日時点** で公式情報を確認できた範囲で書いています。一次情報で確認できなかった部分は「未確認」と明記し、推測では埋めていません。各社の最新情報は、章末と参考欄の公式リンクから確認してください。
:::

前回の復習は、この1枚です。

```mermaid
flowchart LR
    D["大量のデータ"] --> T["学習"]
    T --> M["モデル"]
    M --> S["サービス<br/>(ChatGPT・Claude・Gemini など)"]
    S --> U["私たち"]
```

今回は右側の「**サービス**」の中身を見ていきます。

この記事は、次の6つの章とまとめで進みます。

1. **サービスの中身**：モデル＋周辺機能
2. **提供の形**：アプリ・API・CLI など
3. **料金の仕組み**：月額・従量・クレジット
4. **選ぶ軸**：とくに「データの扱い」
5. **各社と対応表**
6. **用途別の選び方**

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
| 他製品への組み込み | Microsoft 365 Copilot（Office 内）, GitHub Copilot（開発ツール内）。名前は似ていますが別のサービスです | 普段のアプリの中で使いたい人 |

```mermaid
flowchart LR
    M["同じモデル"] --> A["アプリ"]
    M --> B["API"]
    M --> C["CLI"]
    M --> D["Office/IDE への組み込み"]
```

## 3. 料金の仕組み

金額は頻繁に変わるため、ここでは**仕組み**だけを説明します。金額は各社の公式料金ページで確認してください。

```mermaid
flowchart TB
    P["料金の仕組み"] --> A["月額プラン<br/>(個人・チーム向け)"]
    P --> B["API従量課金<br/>(トークン単位)"]
    P --> C["クレジット制<br/>(上限を超えた分・追加分)"]
```

- **月額プラン**：Free → 有料の個人プラン → チーム／法人プラン、と段階的に分かれます。上位プランほど利用上限が大きくなります。
- **API従量課金**：入力と出力のトークン量で課金されます。モデルごとに単価が異なります。
- **クレジット制**：上限を超えたときに追加購入する形などで使われます。

各社が、この3種類のうちどれに対応しているかを表にまとめます（2026年11月13日時点、各社の公式ページで確認できた範囲）。

| サービス | 月額プラン | API従量課金 | クレジット |
|---|---|---|---|
| Claude | ○ | ○ | ○（有料プランで上限を超えたとき。Enterprise は対象外） |
| ChatGPT | ○ | ○ | ○（Codex など一部の機能で、上限を超えたとき） |
| Gemini | ○ | ○（無料枠と有料枠がある） | ○（AI クレジットで上限を延ばせる） |
| Grok | ○（有料プランの存在は公式 FAQ に記載。プラン名は確認できず） | ○ | 確認できず |
| Microsoft Copilot | ○（Microsoft 365 などのライセンス） | 確認できず | ○（Copilot Cowork は Copilot クレジットの従量課金） |
| Perplexity | ○ | ○（Agent API はトークン単価） | ○（Computer の利用に使う） |

- ○は、公式ページに記載があることを示します。「確認できず」は、今回確認できなかったという意味で、「ない」という意味ではありません。
- クレジットの使い道は会社ごとに違います（例：Perplexity は Computer のみ、ChatGPT は Codex など）。
- プラン名と金額は変わりやすいので、ここには書きません。最新は各社の公式料金ページで確認してください。

:::note warn
「API従量課金」と「チャットアプリの月額プラン」は**別の契約**であることが多いです。アプリの有料プランに入っても、APIが使い放題になるわけではありません（一部プランに月次のAPIクレジットが付くものはあります）。
:::

## 4. 選ぶ軸

サービスを選ぶときの軸は、次の4つに整理できます。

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
3. 履歴の**保存期間**

```mermaid
flowchart TB
    I["入力した内容"] --> K{"個人向け？<br/>法人・API？"}
    K -->|個人向け| C["学習に使われる可能性<br/>→ 設定でオフにできるか確認"]
    K -->|法人・API| B["学習に使わない方針が多い<br/>→ 契約・規約を確認"]
```

確認できた内容は次のとおりです（「確認できず」と書いた箇所は、公式ページに記載が見つからなかったものです）。

| サービス | 個人向け | 法人・API |
|---|---|---|
| **ChatGPT** | 確認済み（設定で学習への利用を管理） | 確認済み（法人・APIは別の扱い） |
| **Claude** | 設定は Settings > Privacy の「Help improve Claude」。**新規登録時または利用再開時に自分で選ぶ形**で、後から変更できる（Anthropic 公式発表）。学習に使うことを許可すると保持は最大5年、許可しないと30日。シークレットチャットは学習に使われない | 商用向けは学習に使わない既定（確認済み） |
| **Gemini** | アプリは「Keep Activity」設定で管理（確認済み） | API は**無料枠**ではプロンプトと応答が製品改善に使われる可能性があり、**有料**では使われない（EEA・スイス・英国は無料枠にも有料の条件が適用） |
| **Grok** | 学習に使われる前提。設定「Improve the model」で無効化。Private Chat は学習に使われない | 法人・企業のデータ（入力と出力）は学習に使わないと、Enterprise FAQ に記載。ただし「無料クレジットと引き換えに学習利用を許可する場合がある」とも書かれている。API は、明示的な許可なしに学習しないと公式ドキュメントに記載 |
| **Microsoft Copilot** | 新版アプリ（2026年8月18日以降）は、公式の履歴の説明ページで、プロンプト・回答・ファイルの内容を基盤モデルの学習に使わないと記載。学習の ON/OFF 設定は新版の公式ページに見当たらず、会話履歴の保持期間も**確認できなかった**。旧版アプリは「Training on conversation activity」などの設定で無効化でき、履歴は18か月保持（旧版の公式記事） | Microsoft 365 Copilot は学習に使わない旨を確認 |
| **Perplexity** | 「AI data retention」設定が**既定でオン**（無料/Pro/Max）。オフにしても過去分は削除されない | Enterprise は学習に使わない。アップロードファイルは7日保持 |

:::note warn
- **無料枠・個人向けでは、機密情報や個人情報を入れない**のが基本です。Gemini API の規約でも、無料枠に機密情報を送らないよう明記されています。
- Grok の個人向け FAQ の更新日は **2025年5月12日** と古いため、最新の設定画面で必ず確認してください。
- 表の「確認済み」の細かい内容（保存期間の日数など）は、各社の公式ページで最終確認してください。
:::

## 5. 各社のサービスと対応表

### 5-1. 各社の紹介

モデル名は **2026年11月時点** のものです。

| 会社 | サービス | 主なモデル名 | 最新情報はここから |
|---|---|---|---|
| OpenAI | ChatGPT | GPT-6.2 Astra / GPT-6.2 Sol（API モデル一覧で最新）、GPT-6.1 Terra、GPT-6 Luna など。GPT-6 Astra は一つ前の世代 | [API モデル一覧](https://developers.openai.com/api/docs/models)／[Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes) |
| Anthropic | Claude | Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 | [Claude 料金](https://claude.com/pricing) |
| Google | Gemini | Gemini 4 の4種：Carbon（最上位）、Neon（中間）、Hydrogen（速さと低コスト重視）、Argon（最初のGemini 4） | [AI Studio: モデルの選び方](https://aistudio.google.com/docs/choosing-a-model) |
| xAI | Grok | grok-4.7 | [xAI Docs: Models](https://docs.x.ai/docs/models) |
| Microsoft | Microsoft Copilot（Word・Teams などの業務向け） | OpenAI の GPT 系と Anthropic の Claude 系（Microsoft 365 Copilot では Claude が使われると UI に表示される、と公式に記載）。個別のモデル名は Auto 選択もあり変わりやすいため、記載しない | [Anthropic モデルの説明（Microsoft Learn）](https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor) |
| Microsoft（GitHub） | GitHub Copilot（開発向け。Microsoft Copilot とは別サービス） | 複数社から選べる：OpenAI（GPT-6 Astra など）、Anthropic（Claude Opus 5.5 など）、Google（Gemini 3.8 Flash など）、xAI（Grok 4.7 など）、Microsoft、Moonshot AI | [Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models) |
| Perplexity | Perplexity | Pro は7モデルから選べる（GPT-6.2 Sol、Gemini 4 Neon、Claude Sonnet 5.5、Grok 4.7 など）。Max はさらに GPT-6.2 Astra、Gemini 4 Carbon、Claude Opus 5.5、Claude Fable 5.2（2026年11月19日時点の公式ヘルプ） | [使えるモデル（公式ヘルプ）](https://perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription) |

:::note info
**「Copilot」という名前について**：Microsoft Copilot（Word・Excel・Teams などの業務向け）と GitHub Copilot（VS Code などの開発向け）は、ブランド名が同じでも別のサービスで、使う場所もライセンスも別です（GitHub Copilot のモデル一覧と Microsoft の公式説明で、別々の製品として扱われていることを確認）。
:::

:::note warn
**モデル名について**：ここの名前は、公式ページに載っていたものだけです。**OpenAI**は、GPT-6 Astra が 2026年9月3日に限定的な組織向けから順次提供された、と報じられています（日付は OpenAI の公式フォーラムの告知投稿と報道で確認。公式の発表ページ自体には日付がありません）。その後 GPT-6.2 Astra / Sol が出て、最新になっています。**Google**は、Gemini 4 に Argon・Carbon・Neon・Hydrogen の4種があり、Argon は古い世代の扱いです。ただし ai.google.dev のモデル一覧は Argon しか載せておらず、更新が遅れているようです。迷ったら公式のモデル選択ページを見てください。モデル名は数週間で入れ替わります。
:::

### 5-2. 用途別の対応表（記事1の再掲）

| 会社 | チャット | コーディング | PC操作 |
|---|---|---|---|
| OpenAI | ChatGPT | Codex | Codex デスクトップ（macOS先行） |
| Anthropic | Claude | Claude Code | Claude のデスクトップアプリ（ベータ、macOS・Windows） |
| Google | Gemini | Gemini CLI・Jules | Gemini アプリの Agent（Web ブラウザ上の操作。早期開発段階と公式に記載）／Gemini API の Computer Use ツール（開発者向け。ブラウザ・モバイル・デスクトップ） |
| xAI | Grok | Grok Build | Grok Bot（クラウド上の専用コンピュータでブラウザなどを操作）。自分の PC の画面操作は公式ドキュメントに記載なし |
| Microsoft | Microsoft Copilot | （開発向けは次の行の GitHub Copilot） | Copilot Cowork（Microsoft 365 のメール・資料・予定などを代行。Edge ブラウザでの作業も可能で、PC 画面全体を操作する記載は公式ページになし）。開発者向けの Copilot Studio には、画面を見て操作する computer use がある |
| GitHub（Microsoft） | GitHub Copilot Chat（GitHub.com・IDE） | GitHub Copilot（Microsoft Copilot とは別サービス） | GitHub Copilot computer use（パブリックプレビュー） |
| Perplexity | Perplexity（AI検索） | 専用ツールは公式で確認できず（Perplexity Computer はコード作成も可能と説明） | Comet・Perplexity Computer |

```mermaid
flowchart LR
    U["やりたいこと"] --> C["チャット"]
    U --> D["コーディング"]
    U --> P["PC操作"]
    C --> C1["ChatGPT / Claude / Gemini / Grok / Perplexity"]
    D --> D1["Codex / Claude Code / Gemini CLI / GitHub Copilot"]
    P --> P1["Codex デスクトップ / Claude デスクトップ / Comet など"]
```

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
- **開発**：CLI 型のツールを、普段のエディタ・ターミナルとの相性で選びます。
- **仕事で使う**：④の「データの扱い」を最優先で確認し、法人向けプランやAPIを検討します。

## まとめ

```mermaid
flowchart LR
    M["モデル"] --> S["サービス<br/>= モデル＋周辺機能"]
    S --> F["提供の形・料金・データの扱い"]
    F --> W["自分に合う選び方"]
```

- サービスは「**モデル＋周辺機能**」で、提供の形（アプリ/API/CLI/組み込み）と料金の仕組みが違う。
- 選ぶ軸は **用途・場所・予算・データの扱い**。とくに仕事なら**データの扱い**を先に確認する。
- 最新情報は変化が速いので、各社の公式ページを起点にする。

次回は、これらのサービスの上で動く **AIエージェント** を扱います。

## 参考（公式情報）

確認した公式ページ（取得できなかったものは明記）です。

- OpenAI：[ChatGPT のクレジット](https://help.openai.com/en/articles/12642688)／[API モデル一覧](https://developers.openai.com/api/docs/models)／[GPT-6 Astra](https://openai.com/index/gpt-6-astra/)／[GPT-6.2 Astra・Sol](https://openai.com/id-ID/index/introducing-gpt-6-2-astra-sol/)／[Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes)（Model Release Notes は今回取得できず）
- Anthropic：[消費者向け規約の更新](https://www.anthropic.com/news/updates-to-our-consumer-terms)／[料金](https://claude.com/pricing)／[消費者向けプライバシー記事](https://privacy.claude.com/en/articles/10023580)（2026年3月16日更新）
- Google：[AI Studio: モデルの選び方](https://aistudio.google.com/docs/choosing-a-model)／[モデルカード一覧](https://deepmind.google/models/model-cards/)／[Gemini API 追加利用規約](https://ai.google.dev/gemini-api/terms)（2026年4月28日更新）／[Gemini API 料金](https://ai.google.dev/gemini-api/docs/pricing)／[Gemini アプリのプラン](https://gemini.google/subscriptions/)／[Gemini Agent](https://support.google.com/gemini/answer/16596215)／[Computer Use](https://ai.google.dev/gemini-api/docs/computer-use)
- xAI：[FAQ](https://x.ai/legal/faq)（2025年5月12日更新）／[Enterprise FAQ](https://x.ai/legal/enterprise/faq)／[API のセキュリティ FAQ](https://docs.x.ai/developers/faq/security.md)／[Grok Bot の PC・アプリ](https://docs.x.ai/grok-bot/computer-and-apps.md)／[Models](https://docs.x.ai/docs/models)
- Microsoft：[Copilot プライバシー設定（旧版アプリ向け）](https://support.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-privacy-controls)／[Copilot プライバシー設定（新版）](https://support.microsoft.com/en-us/privacy/microsoft-copilot/privacy-controls)／[Anthropic モデル（Microsoft Learn）](https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor)／[Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/)／[Copilot の履歴と学習（新版）](https://support.microsoft.com/en-us/privacy/microsoft-copilot/activity-history)／[Copilot Studio の computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use)／[Cowork 一般提供のブログ](https://microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available)
- GitHub：[Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- Perplexity：[クレジットの仕組み](https://www.perplexity.ai/help-center/en/articles/13838041-how-credits-work-on-perplexity)／[Agent API のモデルと料金](https://docs.perplexity.ai/docs/agent-api/models.md)／[使えるモデル](https://perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription)／[データ収集](https://intercom.help/perplexity-ai/en/articles/11564572-data-collection-at-perplexity)／[Perplexity Pro とは](https://www.perplexity.ai/help-center/en/articles/10352901-what-is-perplexity-pro)
- 報道（二次情報）：9to5Google・Axios「GPT-6 Astra」（2026年9月3日）経由で公開日を確認
