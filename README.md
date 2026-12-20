# JASMINE-Roman Astrometry

[公開サイト](https://astronasutarou.github.io/jasmine-roman-astrometry/) は
[Zensical](https://zensical.org/docs/) で生成し, GitHub Pages で公開しています.

## ローカルでの確認

各ページの最終更新日を取得するため, Git の履歴を含めてリポジトリを clone します.
リポジトリのルートで次のコマンドを実行してください. GitHub Actions では Python 3.12 を使用しています.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

ブラウザで [http://localhost:8000/](http://localhost:8000/) を開くと, 編集結果を確認できます.

## ページの更新

本文は `docs/` 以下の Markdown ファイルに記述します.
ページの追加やメニューの変更は `zensical.toml` の `[project]` にある `nav` に反映してください.
各項目のパスは `docs/` からの相対パスです.

次のコマンドで GitHub Actions と同じビルドを実行できます.
警告がある場合はビルドが失敗します.

```bash
zensical build --clean --strict
```

## GitHub Pages への公開

Pull Request ではビルドのみを実行します.
`master` または `main` へのプッシュ時には, ビルドに成功すると `site/` の内容が公開されます.
[GitHub Actions](https://github.com/astronasutarou/jasmine-roman-astrometry/actions/workflows/deploy-pages.yml) から手動でビルドと公開を実行することもできます.
