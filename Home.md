# SYCS-Voldemort の Wiki

リポジトリに置くより、読み物として Wiki のほうが向いている記録を置きます。

## ここに置くもの・置かないもの

- **置くもの**: 終わった計画、本番を上げ終えた版の表など。読み返すことはあっても、コードと一緒には変わらない記録。
- **置かないもの**: コードと一緒に変わる仕様と手順（リポジトリの `docs/`）、テストや CI が読む文書、README・CONTRIBUTING・
  ライセンス。こちらはリポジトリが正です。入口は [README.ja.md](https://github.com/SYCS-Development/SYCS-Voldemort/blob/main/README.ja.md)。
- Wiki は PR も CI も通りません。編集できるのは、リポジトリに push できる人だけです（リポジトリの設定）。
- 秘密の値（トークン・パスワード・鍵）と、家のグローバル IP・IPv6 のプレフィックスは書きません（リポジトリと同じ）。
- 手元で読む・直すときは `git clone https://github.com/SYCS-Development/SYCS-Voldemort.wiki.git`（ページは 1 つの `.md`。
  ファイル名の `-` が題の空白になる）。

## ページ

- [[本番の上げ方の記録]] — 本番を上げ終えた版ごとの表（付録 A〜D。Python へ戻す手順は付録 C）。もとは `docs/UPGRADE.ja.md` の付録
- [[管理画面を Rust へ移す計画（W2）]] — 管理画面を Python から Rust へ移した計画（2026-11-30 に終わった）。もとは `rust/apps/admin/PLAN.ja.md`
- [[Web を Rust へ移す計画（W3）]] — 貴金属の公開サイトを Python から Rust へ移した計画（2026-11-30 に終わった）。もとは `rust/apps/web/PLAN.ja.md`
