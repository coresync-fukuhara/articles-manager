<!--
title:   【AI入門①】ChatGPT から約4年。AI・生成 AI・モデル・サービスの違いを図で整理する
tags:    AI,生成AI,LLM,ChatGPT,Claude
private: true
-->
# 【AI入門①】ChatGPT から約4年。AI・生成 AI・モデル・サービスの違いを図で整理する

## TL;DR

- **AI は広い言葉**：AI ⊃ 機械学習 ⊃ 深層学習 ⊃ 生成 AI、という入れ子の関係
- **従来型の AI は「判定する」、生成 AI は「作る」**：欲しい出力の種類で使い分ける
- **モデル ＝ 学習で作られた「AI の中身」**、**サービス ＝ モデルを使いやすい形にしたもの**（ChatGPT・Claude・Gemini は主にサービス名）
- **AI でできることは大きく3つ**：チャット対話 ／ コーディング ／ PC 操作
- 提供状況は変化が速いので、2026年11月13日時点の公式情報で書いています

## はじめに

ChatGPT が公開されたのは **2022年11月30日** です（OpenAI「Introducing ChatGPT」の日付）。2026年11月30日で **満4年** になります。

この4年間で、ChatGPT 以外にも Claude、Gemini、Grok、Microsoft Copilot、GitHub Copilot など、たくさんの AI サービスが登場しました。そのぶん「AI」「生成 AI」「モデル」「サービス」といった言葉が入り混じって、何がどう違うのか分かりにくくなっています。

この記事は、**全体像をつかむための地図**です。まず次の流れを頭に入れてから、読み進めてみてください。

```mermaid
flowchart LR
    D["大量のデータ"] --> T["学習"]
    T --> M["モデル"]
    M --> S["サービス<br/>(ChatGPT・Claude・Gemini など)"]
    S --> U["私たち"]
```

- **モデル**：学習によって作られた「AI の中身」
- **サービス**：モデルを私たちが使いやすい形にした「アプリ・API・ツール」

この記事は、次の5つの章で進みます。

1. **AI とは**：AI という言葉の全体の地図
2. **従来型と生成 AI**：AI の中の2つのタイプの違い
3. **モデル**：どちらにも共通する「AI の中身」
4. **サービス**：モデルを使える形にしたものとの違い
5. **AI でできること**：3つの使い方

:::note info
モデル名や提供状況は変化がとても速いため、この記事は **2026年11月13日時点** で公式情報を確認できた範囲で書いています。一次情報で確認できなかった部分は、その旨を明記しています。
:::

## 1. AI とは

AI（人工知能）は、人間が行う知的な作業（認識・推論・言語理解・判断など）をコンピュータで実現しようとする技術・研究分野の総称です。とても広い言葉で、次のような入れ子の関係で整理されることが多いです。

```mermaid
flowchart TB
    subgraph AI["AI（人工知能）"]
        RB["ルールベース<br/>(人が決めたルールで動く)"]
        subgraph ML["機械学習（データから学ぶ）"]
            CLS["回帰・決定木など"]
            subgraph DL["深層学習（ニューラルネットワーク）"]
                REC["画像認識・音声認識など"]
                GEN["生成 AI（LLM など）"]
            end
        end
    end
```

- **AI**：いちばん広い言葉。人が決めたルールで動くものも含みます
- **機械学習**：データからパターンを学ぶ方法
- **深層学習**：機械学習のうち、多層のニューラルネットワークを使う方法
- **生成 AI**：深層学習を土台に、文章・画像などを作る AI

つまり ChatGPT や Claude は、AI の中の「生成 AI」というグループに入ります。

:::note info
AI の定義に唯一の定説はありません。総務省・経済産業省の「AI事業者ガイドライン（第1.2版）」でも、第1部「AIとは」の関連用語で、AI には現時点で確立された定義がないと明記されています。同じ箇所では、生成 AI を「文章・画像・プログラムなどを生成できる AI モデルに基づく AI の総称」と説明しています（言い換え）。
:::

## 2. 従来型の AI と生成 AI の違い

ひとことで言うと、次の違いです。

- **従来型の AI**：データを「分類・予測・判定」する
- **生成 AI**：文章・画像・音声・コードなどを「新しく作る」

同じ「メール」を題材にすると、違いが分かりやすいです。

```mermaid
flowchart LR
    subgraph A["従来型の AI（判定する）"]
        M1["受信メール"] --> C1["判定モデル"] --> R1["迷惑メール / 通常メール"]
    end
    subgraph B["生成 AI（作る）"]
        M2["受信メール＋指示"] --> C2["生成モデル"] --> R2["返信文の下書き"]
    end
```

| 観点 | 従来型の AI | 生成 AI |
| --- | --- | --- |
| 主な目的 | 分類・予測・判定・異常検知 | 文章・画像・音声・コードなどの生成 |
| 入力 | 決まった形式（画像、数値データなど） | 自由な指示（自然な文章のプロンプト、画像など） |
| 出力 | 用途に沿った決まった結果（ラベル、スコア、数値など） | 内容が幅広い（文章、画像、コードなど） |
| モデルの作り方 | 用途ごとに専用に作ることが多い | 1つのモデルで多様なタスクに対応しやすい |
| 正解 | 正解が明確で、精度を測りやすい | 正解が1つとは限らず、評価が難しい |
| 誤り方 | 判定の間違い | もっともらしいが事実と違う内容（ハルシネーション）を出すことがある |
| 例 | スパム判定、需要予測、画像分類、異常検知 | ChatGPT、Claude、Gemini、画像生成 AI |

この違いは、IPA（情報処理推進機構）の資料「AI利用者のためのセキュリティ豆知識」でも説明されています。

- 従来の AI は用途ごとに使い分ける必要があるのに対し、生成 AI は1つで複数の用途に対応できるため、汎用 AI とも呼ばれる（スライド6）
- 用語集では、従来の AI は決まった形式の入力しか受け付けず、出力も特定の用途に沿ったものに限られる。生成 AI は入力が自由で、出力も幅広い、と整理されている（用語集②）

:::note info
「従来型の AI」は正式な用語ではなく、生成 AI ではない AI をまとめて指す通称です。生成 AI は従来型を置き換えるものではなく、**欲しい出力の種類で使い分ける** のが基本です。たとえば需要予測や異常検知のような「数値を当てる・見つける」仕事は、今でも従来型の手法が主役です。
:::

:::note warn
生成 AI は自然な文章で答えるため、間違っていても自信ありげに見えることがあります。IPA の資料でも、でたらめを答える現象（ハルシネーション）を完全に防ぐ方法はまだ分かっていないとされています。重要な内容は、一次情報で確認する習慣が大切です。
:::

## 3. モデルとは

**モデル** は、大量のデータから学習して得られた「入力を出力に変える仕組み」です。エンジニア向けにたとえると、**「学習によって中身が作られた関数」** です。

- 関数の形（構造）は人が設計する
- 関数の中の数値（パラメータ）は、大量のデータから自動で調整される

```mermaid
flowchart LR
    subgraph L["① 学習（モデルを作る）"]
        DATA["大量のデータ"] --> TRAIN["学習"] --> MODEL["モデル<br/>(調整済みのパラメータ)"]
    end
    subgraph I["② 推論（モデルを使う）"]
        IN["入力"] --> MODEL2["モデル"] --> OUT["出力"]
    end
    MODEL -.->|"できあがったものを使う"| MODEL2
```

私たちが ChatGPT などで普段やっているのは、右側の **推論（できあがったモデルを使うこと）** です。

### LLM（大規模言語モデル）とは

生成 AI の中心にあるのが **LLM** です。大量のテキストから学習し、文脈の続きを予測することで文章を生成します。ごく単純にいうと、次のような「続きを予測する」作業を繰り返しています。

```mermaid
flowchart LR
    P1["今日は天気が"] --> LLM1["LLM"] --> W1["いい"]
    W1 --> P2["今日は天気がいい"] --> LLM2["LLM"] --> W2["ので"]
    W2 --> P3["……（これを繰り返して文章になる）"]
```

### モデルにも種類がある

同じ提供元でも、モデルには「大きさ・速さ・賢さ」の違いがあります（例：Claude の Opus / Sonnet / Haiku、Gemini の Pro / Flash）。一般に、大きいモデルほど賢い一方で、遅くて高価になりやすいです。

また、モデルは学習した時点までの知識しか持っていません。最新の情報が必要なときは、Web 検索などの機能と組み合わせて補います。

### 余談：thinking とマルチモーダル

最近よく聞く2つの言葉を、軽く整理しておきます。

| 用語 | ひとことで | できること | 注意点 |
| --- | --- | --- | --- |
| thinking（推論） | 答える前に「考える」ステップを挟む仕組み | 数学・コード・複雑な計画など、難しい問題で精度が上がりやすい | 時間とコストが増えやすい。画面に出る思考は要約であることが多い |
| マルチモーダル | テキスト以外（画像・音声・動画・PDF など）も扱えること | 画像の説明、音声の文字起こし、資料や動画の理解など | モデルによって対応範囲が違う（例：画像は入力できるが、出力は文章のみ） |

```mermaid
flowchart LR
    subgraph TH["thinking（考えてから答える）"]
        Q1["質問"] --> K["内部で考える<br/>(試行・見直し)"] --> A1["回答"]
    end
    subgraph MM["マルチモーダル（いろいろな形を扱う）"]
        IN2["テキスト・画像・音声・動画"] --> MD["モデル"] --> OUT2["テキスト（モデルによっては画像・音声も）"]
    end
```

- thinking：Anthropic のドキュメントでは、thinking が有効なとき、Claude は答える前に自分の言葉で問題を整理し、いくつかの方法を試し、途中結果を確認する、と説明されています。表示される内容は、思考そのものではなく要約です。Gemini アプリでは「Fast」と「Thinking」を選べます（公式リリースノート）。ChatGPT の GPT-5 世代は、通常のモデルと考えるモデルを自動で切り替える仕組みとして紹介されています（報道経由）
- マルチモーダル：Google の Gemini API のドキュメントでは、テキスト・画像・音声・動画を1つのプロンプトに含められることをマルチモーダルなプロンプトと呼んでいます。一方、Claude の現行モデルはテキストと画像を入力でき、出力はテキストと、公式ドキュメントに書かれています

## 4. モデルとサービスの違い

ここが混同されやすいポイントです。

- **モデル**：AI の中身（GPT、Claude、Gemini など）
- **サービス**：モデルを使いやすくした入れ物（ChatGPT アプリ、Claude アプリ、Gemini アプリ、API など）

| | 例 |
| --- | --- |
| モデル | GPT、Claude Sonnet、Gemini |
| サービス | ChatGPT、Claude、Gemini アプリ |

同じモデルでも、使い方は2通りあります。

```mermaid
flowchart LR
    U["利用者"] --> APP["サービス<br/>(ChatGPT アプリなど)"]
    DEV["開発者"] --> API["API"]
    APP --> MODEL["モデル<br/>(GPT など)"]
    API --> MODEL
```

- 普段使い：アプリ（サービス）から使う
- 開発：API からモデルを呼び出して、自分のアプリに組み込む

### 1つのサービスが複数のモデルを使うこともある

たとえば Microsoft Copilot（Word や Teams などの業務で使う AI アシスタント。開発者向けの GitHub Copilot とは別のサービスです）は、主に OpenAI のモデルを使い、一部の機能では Anthropic の Claude も選べるようになっています。

```mermaid
flowchart LR
    CP["Microsoft Copilot<br/>(サービス)"] --> G["OpenAI のモデル"]
    CP --> CL["Anthropic の Claude<br/>(一部で選択可)"]
```

「ChatGPT はすごい」という言い方も、モデルの話なのか、アプリの話なのかを意識すると、整理しやすくなります。

## 5. AI でできること：使い方は3パターン

同じモデルでも、サービスの形によって「できること」が変わります。大きく3つに分けると整理しやすいです。

```mermaid
flowchart LR
    M["モデル"] --> A["① チャットでの対話"]
    M --> B["② コーディング"]
    M --> C["③ PC 操作"]
    A --> A1["質問・文章作成・要約・翻訳"]
    B --> B1["ファイルを読み書きし、<br/>コマンドを実行する"]
    C --> C1["画面を見て、<br/>マウス・キーボードのように操作する"]
```

任せる範囲は ①→②→③ の順に広がります。そのぶん、権限やリスクにも注意が必要になります。

### ① チャットでの対話

いちばん基本的な使い方です。質問や指示を文章で送ると、文章で返ってきます。文章の作成、要約、翻訳、アイデア出し、画像やファイルについての質問などに使います。

AI が行うのは「答えを返す」ところまでで、実際に何かを実行するのは人です。

### ② コーディング

コードを書くだけでなく、プロジェクトのファイルを読み、編集し、コマンドやテストを実行して、結果を見ながら進める使い方です。ターミナルやエディタ、デスクトップアプリなどから使います。

チャットとの違いは、**手元のファイルやコマンドに AI が直接触れる** ことです。

### ③ PC 操作

AI が画面のスクリーンショットを見て、クリックや入力を行い、アプリを操作する使い方です。API がないアプリや、画面（GUI）でしか操作できないツールにも対応できる点が特徴です。

```mermaid
flowchart LR
    S["画面を見る<br/>(スクリーンショット)"] --> D["次の操作を決める"] --> O["クリック・入力"] --> S
```

:::note warn
PC 操作は、多くがベータやプレビューの段階で、対応する OS やプランにも制限があります。また、画面に映っている個人情報などを AI が見ることになるため、権限の与え方には注意が必要です。
:::

### 各社の対応表

各社の主な対応を、確認できた範囲でまとめます（2026年11月13日時点）。

| 提供元 | ① チャット | ② コーディング | ③ PC 操作 |
| --- | --- | --- | --- |
| OpenAI | ChatGPT | Codex | Codex のデスクトップアプリ（macOS 先行） |
| Anthropic | Claude | Claude Code | Claude のデスクトップアプリ（ベータ。macOS / Windows） |
| Google | Gemini | Gemini CLI / Jules | Gemini アプリの Agent（Web ブラウザ上の操作）／Gemini API の Computer Use ツール（開発者向け） |
| xAI | Grok | Grok Build | Grok Bot（クラウド上の専用コンピュータで操作）。自分の PC の画面操作は記載なし |
| Microsoft | Microsoft Copilot | （開発向けは次の行の GitHub Copilot） | Copilot Cowork（Microsoft 365 のメール・資料・予定などを代行。PC 画面全体を操作する記載は公式ページになし） |
| GitHub（Microsoft） | GitHub Copilot Chat | GitHub Copilot（Microsoft Copilot とは別サービス） | GitHub Copilot の computer use（パブリックプレビュー） |
| Perplexity | Perplexity（AI 検索） | 専用ツールは確認できず（Perplexity Computer はコード作成も可能と説明） | Comet（AI ブラウザ）/ Perplexity Computer |

:::note info
- 「確認できず」「未確認」は、今回の調査で公式情報から確認できなかったという意味で、「非対応」という意味ではありません
- Gemini Agent は、公式ページで「早期開発段階」と説明されています。Grok Bot が操作するのは、自分の PC ではなくクラウド上の専用コンピュータです
- Microsoft Copilot（業務アプリ向けのチャット）と GitHub Copilot（開発向け）は、名前は似ていますが別のサービスです。同じ「Copilot」でも、使う場所とライセンスが異なります（GitHub Copilot のモデル一覧と Microsoft の公式説明で、別々の製品として扱われていることを確認）
- 提供状況（プレビュー・対応 OS・利用できるプラン）は変化が速いため、使う前に各社の公式ページで確認してください
- 各社のサービスごとの詳しい比較は、別の記事で扱います
:::

## まとめ

- **AI ⊃ 機械学習 ⊃ 深層学習 ⊃ 生成 AI**。ChatGPT や Claude は生成 AI の一種です
- 従来型の AI は「判定する」、生成 AI は「作る」。使い分けが基本です
- **モデルは AI の中身、サービスはその使いやすい入れ物**。同じモデルをアプリでも API でも使えます
- 使い方は **チャット／コーディング／PC 操作** の3パターン。任せる範囲が広がるほど、権限とリスクにも注意が必要です
- どのサービスも、答えをそのまま信じず、重要な内容は一次情報で確認しましょう

なお、AI がツールを使いながら自分で手順を進める「AI エージェント」と、各社サービスの詳しい比較は、別の記事で扱います。

## 参考（一次情報を優先）

- 総務省・経済産業省：[AI事業者ガイドライン（第1.2版）](https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/pdf/20260331_1.pdf)（第1部「AIとは」）
- IPA：[AI利用者のためのセキュリティ豆知識（AIの基礎知識）](https://www.ipa.go.jp/digital/ai/security/rcu1hd0000009h9u-att/1-1.pdf)（スライド6、用語集②）
- OpenAI：[Introducing ChatGPT（2022-11-30）](https://openai.com/index/chatgpt/)、[Codex](https://openai.com/codex/)、[Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes)
- Anthropic：[Claude モデル概要](https://platform.claude.com/docs/en/about-claude/models/overview)、[Thinking](https://platform.claude.com/docs/build-with-claude/thinking)、[Claude Code の computer use](https://code.claude.com/docs/en/computer-use)、[Claude で PC を操作する（ヘルプ）](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork)
- Google：[Gemini アプリ リリースノート](https://gemini.google/release-notes/)、[Jules extension for Gemini CLI](https://developers.googleblog.com/en/introducing-the-jules-extension-for-gemini-cli/)、[Gemini API マルチモーダル（prompting with media）](https://ai.google.dev/tutorials/prompting_with_media)
- xAI：[docs.x.ai リリースノート](https://docs.x.ai/release-notes)
- GitHub / Microsoft：[GitHub Copilot の computer use](https://docs.github.com/en/copilot/concepts/agents/computer-use)、[Microsoft 365 Copilot 概要](https://learn.microsoft.com/microsoft-365/copilot/microsoft-365-copilot-overview)
- Perplexity：[Introducing Perplexity Computer](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer)
