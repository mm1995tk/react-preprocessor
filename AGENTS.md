## リリース

main に入れることと、外に出すことを分けている（skill `release-setup`）。

- 形: タグ
- 重い CI: 無し
- リリースのやり方:
  - 安定版: タグ `v<版>`・週に 1 回・承認なし
- 外に出る経路: `.github/workflows/release.yml`（タグ `v*` の push で、検査してから npm に公開する）
- main から直接出る経路: `.github/workflows/pages.yml`（main への push で、`website/` を作って GitHub Pages に公開する。サイトは戻しやすく利用者の手元に残らないので、main から出したままにしている）
