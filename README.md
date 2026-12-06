# webmarketers-hub: オウンドメディア（ブログ）サイト（デモ）

**架空のBtoBマーケティング向けメディアのデモサイトです。記事・会社は実在しません。** 画面の下には常に「デモサイト」の帯が出ます。

制作：ミハトWEB制作

- 公開URL: https://webmarketers-hub.vercel.app/
- 技術: Next.js 16（App Router）/ React 19 / TypeScript / Tailwind CSS 4 / microCMS（ヘッドレスCMS）
- 内容: 記事一覧、記事詳細、カテゴリー別一覧、キーワード検索。記事はデモ用に作った架空の文章で、microCMS から取得します。

## 動かし方

microCMS のアカウント（無料枠あり）が必要です。

1. microCMS で「記事」「カテゴリー」のAPIを作り、`.env.local` に次を書きます（コードは `src/lib/microcms.ts`）。
   ```
   MICROCMS_SERVICE_DOMAIN=あなたのサービスID
   MICROCMS_API_KEY=あなたのAPIキー
   ```
2. `npm install` のあと `npm run dev`（http://localhost:3000）。
3. `scripts/seed.mjs` で、デモ用の記事を microCMS に入れられます。

`.env.local` は公開しないでください（キーが入ります）。

**English summary**

A demo corporate-blog / owned-media site built with Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 and microCMS (headless CMS). The publisher and articles are fictional; a "demo site" bar is always shown. Features: article list, article detail, category pages and keyword search. Articles are fetched from microCMS.

- Live demo: https://webmarketers-hub.vercel.app/
- Run locally: create a microCMS service with "articles" and "categories" APIs, put `MICROCMS_SERVICE_DOMAIN` and `MICROCMS_API_KEY` in `.env.local`, then `npm install` and `npm run dev`. `scripts/seed.mjs` loads the demo articles.
