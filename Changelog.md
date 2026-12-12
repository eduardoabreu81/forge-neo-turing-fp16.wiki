# Changelog

See also the [releases](https://github.com/eduardoabreu81/forge-neo-turing-fp16/releases).

## v0.2.0 - BF16 Files Keep Their Half Precision

- **BF16 files stay in half precision** - on a GPU without bfloat16 with room for float32 weights (Titan RTX, RTX 2080 Ti), Forge Neo used to widen a BF16 file to float32 and keep float32 compute. It now keeps the file's own half precision, so the model computes in float16 in half the memory. RTX 2070: a MOSS-Image BF16 merge went from 78 to 24 seconds a picture.
- **Measured on a Titan RTX** by [mirabarukaso](https://github.com/eduardoabreu81/forge-neo-turing-fp16/issues/1): MOSS-Image SFT BF16 with the 8-step LoRA at about 1.95 seconds a step, in 9.7 GB of video memory instead of 19.4 GB.
