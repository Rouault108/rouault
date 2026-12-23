# Rouault

Rouaultは、個人的なノートを落ち着いて読むためのWebアプリケーションです。  
一般的なドキュメントサイトやナレッジベースとは異なり、Markdown形式で蓄積したノートを**通読すること**を重視しています。

現在の実装では、Eleventyによる静的サイト生成を基盤としています。文書の意味構造を表す静的HTMLを基本とし、操作が必要な箇所にのみ軽量なJavaScript処理（plain enhancer）で機能を追加しています。検索にはMiniSearchとSuzumeを用いたWeb Worker検索を採用し、コンテンツは共通コンパイラとMarkdown変換パイプラインで管理しています。

## 文書の位置づけと参照先

READMEは、リポジトリの概要と参照先を示す文書です。現在の実装については`package.json`、設定ファイル、実装コード、テストを、作業規約については[AGENTS.md](AGENTS.md)を参照してください。

### 文書体系

- [docs/README.md](docs/README.md): 文書の分類、正本の扱い、現行文書の完全な一覧
- [docs/workflows/README.md](docs/workflows/README.md): 判断・計画・限定実装・精査に共通する作業手順
- `docs/contracts/`: 機能契約の正本。個別契約の一覧は[docs/README.md](docs/README.md)を参照
- `docs/design-system/`: デザインシステムの契約の正本
- `docs/references/`: 型定義、詳細なスキーマ、詳細表、棚卸しの記録
- `docs/guides/`: 執筆・実装・運用の手引き
- `docs/architecture/`: 現在のアーキテクチャの記録
- `docs/adr/`: 設計判断の経緯
- `docs/old/`と`docs/temporary/`: 現行の契約としては扱わない履歴資料

個別機能の仕様や表現形式については、対応する`docs/contracts/`、`docs/design-system/`、`docs/guides/`を正本とします。個別機能や契約の全一覧をREADMEで重複して管理せず、現行の文書目録は[docs/README.md](docs/README.md)を正本とします。

## 設計の目的

Rouaultは、個人的なノートの閲覧に特化したWebアプリケーションです。次の点を重視しています。

- Markdown形式のノートを落ち着いて通読できること
- サイドバーと目次（TOC）から文書内の各節や他の文書へ移動できること
- MiniSearchとSuzumeを用いたWeb Worker検索で全文検索できること
- JavaScriptが無効でも情報構造が保たれ、主要な移動経路を利用できること
- 操作が必要な箇所にのみ段階的に機能を追加すること

JavaScriptなしで保証する基本機能（no-JS baseline）は、本文の閲覧、静的な情報構造、通常のリンクによる主要な移動経路を対象とします。任意の検索語を用いた全文検索や動的なフィルター処理にはJavaScriptが必要です。

Catalog fallbackは、JavaScriptの実行中に通常の全文検索（Worker検索）が失敗した場合に、メタデータを対象とするCatalog検索へ切り替えるための仕組みです。

## 技術スタック

- 静的サイト生成（SSG）: Eleventy
- UI: 文書の意味構造を表す静的HTMLを基本とし、操作が必要な箇所にplain enhancerを使用
- 言語: TypeScript
- ビルド時SSR: Eleventyと、ノートを標準のHTML要素へ変換する処理（native note lowering）
- コンテンツ処理: 共通コンパイラとMarkdown変換パイプライン
- 検索: MiniSearchとSuzume（Web Worker）。障害時のみCatalog検索に切り替え
- コードハイライト: Shiki
- 数式: KaTeX
- テスト: Vitest（Node、SSR、Browser Mode）とPlaywright

## 現行構成

```text
.
├─ .github/                   # CI、リリース、リポジトリ運用の自動化
├─ build/                     # ビルド時にのみ実行する処理: コンテンツ、ナビゲーション、データ投影、検索、remark・rehypeなど
├─ content/                   # ノート本文、メタデータ（frontmatter）、関連アセット
├─ docs/                      # 契約、デザインシステム、ガイド、設計判断の記録（ADR）、参照資料
├─ examples/                  # 執筆、メディア、マニフェストの例
├─ external-action-snapshots/ # GitHub Actionsで利用する外部アクションの参照設定を監査するための記録
├─ scripts/                   # コード生成、ビルド、CI、コンテンツ同期、デプロイ補助
├─ shared/                    # ビルド時と実行時で共有するドメインロジック
├─ src/                       # テンプレート、ルーター、クライアント、部品、レイアウト、検索、テーマ
├─ test/                      # node / browser / ssr / e2e
├─ tools/                     # ui-checkなどの開発ツール
├─ types/                     # リポジトリ全体で使用する補助的な型定義
└─ package.json
```

## 主なエントリーポイント

ページ生成のエントリーポイント:

- `src/index.11ty.ts`
- `src/notes.11ty.ts`
- `src/search.11ty.ts`
- `src/about.11ty.ts`
- `src/corpora.11ty.ts`
- `src/corpora-index.11ty.ts`
- `src/tags.11ty.ts`
- `src/404.11ty.ts`

ビルド処理の主な参照先:

- `eleventy.config.ts`: 静的ページ生成と開発サーバーの設定
- `build/content/`: コンテンツのスキーマ、共通コンパイラ、JSON生成のエントリーポイント
- `build/rehype/native-note-lowering.ts`: ノートのUIを標準のHTML要素で構成される静的HTMLに変換するビルド時の処理

クライアント側のエントリーポイント:

- `src/client.ts`
- `src/router/router.ts`
- `src/search/search-core.ts`
- `src/client/hydration/scheduler.ts` / `src/client/hydration/registry.ts`: plain enhancerおよびLitに依存しないカスタム要素の起動管理
- `src/client/post-hydrate/`: ユーザー操作に応答するplain enhancer

## 開発環境

### 必要な実行環境

- Node.js 24.x
- pnpm 11.x

`.node-version`、`package.json`の`engines`、`packageManager`を基準にしています。

### セットアップ

```powershell
pnpm install
```

### 開発サーバー

```powershell
pnpm dev
```

### コード整形とエディター設定

コードの整形にはBiome、静的解析にはESLint（型情報を用いた安全性の検査とWeb Componentsの検査を含む）、型チェックにはtscを使用します。VS Codeでは、Biome（`biomejs.biome`）とESLint（`dbaeumer.vscode-eslint`）の拡張機能を推奨します。フォーマッターにはBiomeのみを使用し、同じファイルに複数のフォーマッターを適用しないでください。整形の対象、生成物の扱い、Markdownの例外、HTMLの空白の保持については[整形ガイド](docs/guides/formatting.md)を参照してください。

## よく使うコマンド

```powershell
pnpm build                  # 通常ビルド
pnpm build:production       # 本番環境向けのビルドと成果物の検証（要 ROUAULT_SITE_ORIGIN）
pnpm build:client           # クライアント用の配信ファイルのみ生成
pnpm build:images           # 画像生成

pnpm ui:check               # UI確認用のサンドボックスを起動
pnpm ui:screenshot          # UI確認用のスクリーンショットを生成・検証

pnpm test:node              # 純粋なロジック、ポリシー、パーサー、データ投影の補助処理
pnpm test:browser           # plain enhancerとLitに依存しないカスタム要素がブラウザー上で満たすべき動作仕様
pnpm test:ssr               # ビルド時の処理、最終DOM、静的成果物、CSS構造
pnpm test:e2e               # アプリケーションの共通構造（app shell）、JavaScriptなしの基本機能、ルーター、検索、主要な移動経路
pnpm test                   # test:node + test:ssr + test:browser
pnpm test:extended          # e2e:production + e2e:dev

pnpm lint                   # ESLintによる静的解析
pnpm lint:fix               # ESLintによる自動修正とBiomeによる整形・書き込み
pnpm format                 # Biomeによる整形・書き込み
pnpm typecheck              # アプリとNode.js用コードの型チェック
pnpm validate:note-links    # ノート原稿内のリンク検証
pnpm check                  # lint + typecheck + test + ノートのリンク検証 + 本番用コードと検索処理のインポート境界の検証
pnpm verify                 # check + リンクに関する契約の受け入れ検証 + test:extended

pnpm notes:stamp-updated    # ノートの更新日時を記録（updatedフィールドを更新）
pnpm sync:link-cards        # リンクカードのメタデータを同期
```

`package.json`の`scripts`をコマンド定義の正本とします。

## ビルドの流れ

通常のビルドは、おおむね次の順序で実行します。

1. クライアント用の配信ファイルを生成する
2. 画像を生成する
3. Eleventyで静的ページを生成する
4. ナビゲーション用の成果物を出力する
5. 検索用の成果物を出力する

本番環境向けのビルドコマンドは`pnpm build:production`です。`dist/`を再生成し、本番環境向けの設定で通常のビルドを実行します。生成後にCSS、フォント、サイトURL、HTML、検索用の成果物を検証します。

- `ROUAULT_SITE_ORIGIN`は必須です。公開先のHTTPまたはHTTPSのオリジン（スキーム、ホスト名、必要に応じてポート番号）を指定し、認証情報、クエリ、フラグメント、`/`以外のパスを含めないでください。
- `ROUAULT_BASE_PATH`は任意です。ルートパスで配信する場合は未設定または空文字とし、サブパスで配信する場合は実際の配信パスを指定します。
- `ROUAULT_BUILD_LABEL`は任意です。

本番ビルドの診断時に使用するビルドラベルは、次の優先順位で決定します。

1. 明示された`ROUAULT_BUILD_LABEL`
2. `GITHUB_SHA`の先頭7文字
3. どちらもない場合は`production local`

PowerShellでは、必須のオリジンと任意のラベルを次のように指定できます。`https://example.com`は実際の公開先オリジンに置き換えてください。この例は`ROUAULT_BASE_PATH`の既存値を変更しません。

```powershell
# https://example.com は例です。実際の公開先オリジンに置き換えてください。
$previousSiteOrigin = $env:ROUAULT_SITE_ORIGIN
$previousBuildLabel = $env:ROUAULT_BUILD_LABEL
try {
    $env:ROUAULT_SITE_ORIGIN = 'https://example.com'
    # 任意: 成果物の生成元（コミットなど）を明示したい場合だけ指定します。
    $env:ROUAULT_BUILD_LABEL = git rev-parse --short HEAD
    pnpm build:production
} finally {
    $env:ROUAULT_SITE_ORIGIN = $previousSiteOrigin
    $env:ROUAULT_BUILD_LABEL = $previousBuildLabel
}
```

デプロイ全体の手順は`docs/guides/operations/deployment.md`を参照してください。ビルドラベルを決定する順序については、実装コードである`scripts/run-production-build.ts`を正本とします。

## テスト方針

Rouaultでは、**保証する内容**に応じてテストの配置先を分けています。

- `test/node/`
  - 純粋なロジック
  - 正規化
  - URL・パス・ルーターのポリシー
  - パーサーの補助処理
  - 実際のブラウザーを必要としない補助処理

- `test/browser/`
  - plain enhancerとLitに依存しないカスタム要素の公開DOMの契約
  - Shadow DOM
  - キーボード、ポインター、フォーカス
  - ARIA、状態遷移

- `test/ssr/`
  - Markdown、rehype、remark、ビルド時の変換
  - ノートの最終的なDOM構造に関する契約
  - データ投影とシリアライズ
  - ハイドレーションの上限（hydration budget）
  - 静的成果物の構造
  - CSSの構造に関する契約

- `test/e2e/`
  - アプリケーションの共通構造との統合
  - JavaScriptなしで保証する基本機能
  - ルーター、履歴、検索
  - ノートを閲覧する一連の操作
  - 主要な利用体験の最終確認

詳細は`docs/contracts/testing-taxonomy.md`を参照してください。
テスト基盤の責務範囲についても、同契約を正本とします。これには、ブラウザーテストの実行基盤、使用するブラウザーの選択、テスト用データとDOMの準備および後片付けが含まれます。

## 現在の設計上の要点

- まず文書の意味構造を表す静的HTMLと、JavaScriptなしで利用できる基本機能を整え、plain enhancerは操作が必要な箇所に限定します
- ルーターが正式に受け付ける入力形式は`NavigationEnvelope`です
- ハイドレーションの起動条件はschedulerとregistryが管理します
- サイドバーはサーバーが生成したナビゲーションを基本とし、通常のDOM（light DOM）内のnav要素を根とする部分木を正本とします
- URLに保持する状態は、共有および再構成が可能なものに限ります

## 開発原則

- 本文の読みやすさを最優先する
- 表示上の都合による変更をコンテンツ資産に持ち込まない
- ルーター、検索、Markdown変換、データ投影、レイアウトの責務を分離し、混在させない
- 静的成果物を正本とする原則（static-first）を崩さない
- 一時的な回避策を恒久仕様にしない

## ライセンス

当サイトの文章は、別途記載がない限り、Creative Commons Attribution 4.0 International License（CC BY 4.0）の下で利用を許諾します。

ただし、引用部分、第三者著作物、外部サイトのスクリーンショット、ロゴ・商標、埋め込みコンテンツ、その他の個別の注記がある素材の権利は各権利者に帰属し、これらの素材は上記CC BY 4.0の対象外です。

個別の注記がある場合は、当該注記を優先します。
