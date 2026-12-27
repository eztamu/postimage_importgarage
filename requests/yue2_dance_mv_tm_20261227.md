# TMダンスMV（EXCEL/AI版）用 YuE2曲生成リクエスト

対象動画: dance_mv_tm_h3_v4_silent.mp4（10.125秒、無音）
用途: 10秒ループダンスMVのBGM。インスト、歌なし。

## 実行コマンド（Pi: turbo-pi-02）

```bash
cd /home/turbo/project/22_MakeMusic
cat > lyrics/dance_mv_tm.txt <<'EOF'
[Instrumental]
EOF
.venv/bin/python3 yue_gen.py \
  --style "instrumental, funky EDM, electro swing, punchy drums, slap bass, brass stabs, synth lead, handclaps, 160 bpm, energetic, dance, no vocals" \
  --lyrics-file lyrics/dance_mv_tm.txt \
  --seconds 30 \
  --seed 2712
```

## 狙い

- BPM160: 10秒で約26拍。冒頭の手のひら突き出し、EXCEL、真俯瞰、AIジャンプ、最後の顔アップ復帰にビートが乗りやすい
- ファンク＋EDM＋ブラス: 白背景・黒赤タイポグラフィの実験的MVに合う、明るく跳ねる質感
- 30秒生成して、盛り上がりの良い10秒を切り出してループに合わせる（編集はClaude側）

## 受け取り後（Claude側の作業）

1. mp3を受け取る
2. ビート位置を測って、動画の決め場面（EXCEL表示・AIジャンプ着地・終了フリーズ）に合う10.125秒を切り出す
3. ループが途切れないよう頭尾を調整してmux、無音版と並べて納品
