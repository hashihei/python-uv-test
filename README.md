## project
python uv コマンドを用いた開発の練習プロジェクト

## Reference
https://docs.astral.sh/uv/
https://speakerdeck.com/mickey_kubo/pythonpatukeziguan-li-uv-wan-quan-ru-men?slide=4

## procedure
1. プロジェクト初期化
> uv init [project-name]
> cd [project-name]
> uv version

2. 仮想環境の作成
> uv venv
> source .venv/bin/activate

3. パッケージ操作
> uv add numpy pandas
> uv remove numpy
* 依存関係はpyproject.toml とuv.lock に記載される
