# GroupNorm SiLU PR Evidence

Artifacts for `codex/optimize-group-norm-silu`.

- `main/`: evidence from `origin/main` at `144038fba`
- `pr/`: evidence from PR commit `e844f696d`

Both video generations use HunyuanVideo with:

```text
prompt="A cat and a dog baking a cake together in a kitchen."
num_frames=9, width=320, height=192, num_inference_steps=2, seed=2026
SGLANG_USE_CUDA_HUNYUANVIDEO_GROUP_NORM_SILU=1
```
