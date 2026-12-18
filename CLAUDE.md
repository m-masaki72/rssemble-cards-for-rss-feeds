# CLAUDE.md

## Overview

WordPress プラグイン。複数のRSSフィードを取得し、OGP画像付きカードグリッドとして表示する。外部サービス依存なし（WordPress組み込みのSimplePie・トランジェント・DOMDocumentのみ使用）。PHP 7.4+、WordPress 6.0+。

WordPress.org で公開中（スラグ `rssemble-cards-for-rss-feeds`、https://wordpress.org/plugins/rssemble-cards-for-rss-feeds/ ）。プラグイン本体は同名のサブフォルダ `rssemble-cards-for-rss-feeds/`（SVN `trunk/` に相当）。

手順書は `.claude/skills/`（`release.md`・`bump-version.md`・`feature-checklist.md`・`submit-to-wporg.md`）。

## Commands

```bash
php tests/run.php                       # PHP ユニットテスト（PHPUnit不要、独自ランナー）
npm test                                # Playwright E2E（tests/e2e、docs/ を file:// で開く）
php -S localhost:8080 preview/router.php  # WordPress不要のプレビュー（preview/wp-stub.php で WP API をモック）
# → http://localhost:8080/?feed=https://example.com/feed
npm run zip                             # WordPress.org 提出用 ZIP
node scripts/po2mo.js                   # .po → .mo コンパイル（引数なしで languages/*.po を全処理）
node scripts/generate-assets.js         # wp-assets/ のバナー・アイコンを再生成（Playwright）
```

## デプロイ（GitHub Actions）

- `git tag v1.x.x && git push origin v1.x.x` で `release.yml` が動き、GitHub Release 作成＋`10up/action-wordpress-plugin-deploy` で WordPress.org SVN へ（本体 → `trunk/`、`wp-assets/` → `assets/`）
- `wp-assets/` の画像はコード変更で自動更新されない。変えたら `node scripts/generate-assets.js` で再生成してからタグを push する
- `sync-docs.yml`: main へのフロントCSS変更の push で `docs/` に CSS をコピーして自動コミットする
- バージョンは `rssemble-cards-for-rss-feeds/rssemble-cards-for-rss-feeds.php`・`package.json`・`readme.txt`・`readme-ja.txt` の4ファイルを同時に上げる

## Key Constraints

- プレフィックス：関数・クラス・定数・フック・オプション・トランジェントキー・nonce はすべて `rssecafo_` / `RSSECAFO_`（旧名 `rss_d_` は廃止済み）
- フロントエンドCSSクラス名は `rss-d-*`。プレフィックスとは別体系の**現行仕様**で、古い命名ではない
- 設定は `rssecafo_settings` オプション。`RSSECAFO_Plugin::get_settings()` でデフォルトとマージして取得
- トランジェントキー：RSS = `rssecafo_feed_{md5(url)}`、OGP = `rssecafo_ogp_{md5(url)}`
- キャッシュ：SimplePie 側は無効化し、プラグインのトランジェントで一元管理。期限切れは古いキャッシュを返して WP-Cron（`rssecafo_refresh_feed` / `rssecafo_refresh_ogp`）で更新、取得失敗時も stale を表示
- 画像解決の優先順位：RSS内画像（media:content → media:thumbnail → enclosure）→ OGP → デフォルト画像
- アンインストール時は設定オプションのみ削除（トランジェントは自然失効に任せる）

## 過去に誤指摘した内容

- `Tested up to: 7.1` は**正しい値**。「存在しないバージョン」と指摘しない。確認が必要なら https://api.wordpress.org/core/version-check/1.7/ を実際に fetch する

## 機能追加・変更時のチェックリスト

1. `readme.txt` / `readme-ja.txt` — Features・Changelog セクション
2. `includes/class-admin.php` — About タブの「主な機能」リスト（`rss-d-about-card` 内 `<ul>`）
3. `languages/rssemble-cards-for-rss-feeds-ja.po` — 新規文字列を追記し `node scripts/po2mo.js` で `.mo` を再コンパイル
4. `docs/index.html` — 特徴セクション・パラメーター一覧（docs は WordPress.org のランディングページ）
