# AGENTS.md

## 概要
- このリポジトリは書籍ビルド/公開用の Composite GitHub Actions 集。実装は `build/action.yml` と `publish/action.yml`。
- ルートにアプリ用の package manifest はない。Ruby/Re:VIEW 関連ファイルは `build/shares/`（Action が作業ディレクトリへコピーする共通ファイル）と `build/test/`（CI 用フィクスチャ）にある。

## 主要な挙動
- `build/action.yml`: `build/shares/.` を `inputs.working-directory` にコピーし、`ruby/setup-ruby`（`bundler-cache: true`）を実行後、作業ディレクトリで `bundle exec rake convert_md` を実行する。続けて `config.yml` の先頭に `inherit: ["config.common.yml"]` を `sed` で追加し、`docker run --rm -v \`pwd\`:/work vvakame/review:5.9 /bin/sh -c "cd /work && review-pdfmaker config.yml"` で PDF を生成する。
- `build/shares/Rakefile` は `*.md -> *.re` 変換（`md2review --render-link-in-footnote`）を提供する。`build/test/Rakefile` はテスト用の簡易 Rakefile で、挙動が異なるため共有ファイル変更時は両方を意識する。
- `publish/action.yml`: 固定ロール `arn:aws:iam::009775665146:role/publish-np-complete-book-role`（`us-west-2`）を Assume Role し、`book.pdf` を `s3://np-complete-books/pdf/<repo-name>.pdf` に `public-read`・`cache-control max-age=900` でアップロードする。実行時のカレントディレクトリに `book.pdf` が必要。

## 検証
- CI は `.github/workflows/build.yml`。PR で `./build` Action を `working-directory: ./build/test` で実行し、`config.yml` の内容、`Rakefile/Gemfile/Gemfile.lock/chap1.re/book.pdf` の生成を確認する。
- ローカルで Action 全体を再現する場合は Docker と Ruby 実行環境が必要。`build/test` 単体で試す場合でも、実際の Action は `build/shares/` をコピーしてから動く点に注意する。
- 専用の lint/typecheck コマンドはリポジトリ内に定義されていない。変更後は最低限、影響した workflow/action の YAML とシェルを目視確認し、可能なら GitHub Actions 実行で確認する。

## ワークフロー/運用
- `.github/workflows/update-tag.yml` はメジャータグ更新用。毎日 00:00 JST（`cron: '0 15 * * *'`）に `v1` を `HEAD` に合わせるが、既に同じコミットならスキップする。`v[0-9]*` ブランチ push と `workflow_dispatch` でも実行される。
- 依存更新は `renovate.json` で管理。Action 参照はコミット SHA pin、Ruby/Ruby setup-ruby はグループ化されている。