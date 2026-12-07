# ffmpeg loudnorm linear=true silently falls back to dynamic mode

**日期：** 2026-12-07

## 問題

Two-pass `loudnorm` (pass 1 measures, pass 2 uses `measured_*` + `linear=true`) on a film score with a big quiet-to-loud range. After adding a few dB of EQ boost before it, the output dynamics were crushed. Pass 1 JSON showed:

```
"input_tp" : "1.14",
"output_lra" : "8.00",           # input LRA was 17.9
"normalization_type" : "dynamic",
```

The near-silent section of the film was pushed up, and the climax was pushed down.

## 原因

`linear=true` is only a request. loudnorm can apply one fixed gain only if `measured_TP + offset` stays under the `TP` target (and the LRA fits the `LRA` target). The EQ boost raised the true peak to +1.1 dBTP, so the linear gain would overshoot the ceiling. loudnorm then silently switches to dynamic mode, which is a compressor. It prints no warning; only `normalization_type` in the JSON shows it.

## 解法

Do the two jobs separately: fixed gain for loudness, and a true-peak limiter for the ceiling.

```bash
EQ="highpass=f=28,equalizer=f=480:t=q:w=1.0:g=3,equalizer=f=1800:t=q:w=1.2:g=2"
I=$(ffmpeg -hide_banner -i in.wav -af "$EQ,loudnorm=print_format=json" -f null - 2>&1 \
    | sed -n '/^{/,/^}/p' | python3 -c "import sys,json;print(json.load(sys.stdin)['input_i'])")
GAIN=$(python3 -c "print(round(-14.0 - float('$I'), 2))")
ffmpeg -i in.wav -af "$EQ,volume=${GAIN}dB,aresample=192000,alimiter=limit=0.79:attack=4:release=90:level=false,aresample=48000" out.wav
```

Result: -14.2 LUFS, -2.0 dBTP, and the LRA stayed at 17.5 LU instead of 8. Upsampling 4× around `alimiter` makes its sample-peak limit approximate a true-peak limit.

## 關鍵洞察

- Always read `normalization_type` in the pass-1 JSON. `dynamic` means your dynamics are about to be compressed.
- Set `level=false` on `alimiter`. Otherwise it auto-normalizes the output level and undoes your gain.
