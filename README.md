# WASD Finger Drum

`HTML + JavaScript` だけで動く、WASD対応のフィンガードラムです。

## キーマップ

- `W` = Cymbal
- `A` = Kick
- `S` = Snare
- `D` = Clap

## 音源の置き場所

現在は以下のファイル名で `sounds/` に配置済みです。

- `sounds/cymbal.mp3`
- `sounds/kick.mp3`
- `sounds/snare.mp3`
- `sounds/clap.mp3`

別の拡張子や名前に変えたい場合は、[`index.html`](./index.html) の `PAD_CONFIG` にある `path` を編集してください。

## 起動方法

ブラウザで [`index.html`](./index.html) を開けば動きます。

音源読み込みの安定性を優先するなら、ローカルサーバー経由がおすすめです。

```bash
python3 -m http.server 8000
```

その後、`http://localhost:8000` をブラウザで開いてください。

## メモ

- `clap` については、元フォルダの `crap.mp3` を `sounds/clap.mp3` として取り込んでいます。
- 音源がまだ置かれていない場合でも、内蔵のフォールバック音で各パートを鳴らせます。
- 見た目は黒背景に白を基調にしつつ、入力ごとにモニターと背景が反応するようにしています。
