# Krea2 Raw JPAF_CELPAINT LoRA

English version. The default README is Chinese.

This is a Krea2 Raw style LoRA for a clean `JPAF_CELPAINT` look: restrained color, clear linework, lived-in backgrounds, and low-density unreadable surface marks.

- Hugging Face: https://huggingface.co/Komorebi1995/krea2-raw-jpaf-celpaint-lora
- GitHub: https://github.com/Hana19951208/krea2-raw-jpaf-celpaint-lora
- Trigger: put `JPAF_CELPAINT.` at the beginning of the prompt.
- Recommended: `krea2_raw_jpaf_celpaint_full_v1_000000750.safetensors`, strength `0.8`.
- Backup: `krea2_raw_jpaf_celpaint_full_v1_000001000.safetensors`, strength `0.6`.

## strength=0.8 step comparison

<img src="images/strength_0_8_step_comparison_grid.jpg" width="1100">

Rows are base, step 750, step 1000, step 1250, and step 1500 final. Later checkpoints tend to darken the image and increase pose/composition absorption.

## Validation chain

```text
UNETLoader: krea2_turbo_fp8_scaled.safetensors
CLIPLoader: qwen3vl_4b_fp8_scaled.safetensors, type=krea2, device=default
VAELoader: qwen_image_vae.safetensors
EmptyLatentImage: 1280x720
KSampler: euler/simple, steps=8, cfg=1
```

Full validation: 104 images. Result: `CONDITIONAL_PASS`.
