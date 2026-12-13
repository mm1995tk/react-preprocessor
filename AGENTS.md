## リリース

main に入れることと、外に出すことを分けている（skill `release-setup`）。

- 形: タグ
- 重い CI: 無し
- リリースのやり方:
  - 安定版: ワークフロー `release.yml`（入力 `bump`）・週に 1 回・承認なし
- 外に出る経路: `.github/workflows/release.yml`（`ref` の commit で、最新の `v*` タグから次の版を数えて検査し、版を書いた commit を main の外に作ってタグ `v<版>` だけを push し、npm に公開する）
- main から直接出る経路: `.github/workflows/pages.yml`（main への push で、`website/` を作って GitHub Pages に公開する。サイトは戻しやすく利用者の手元に残らないので、main から出したままにしている）
