# Krea2 Raw JPAF_CELPAINT LoRA

A Krea2 Raw style LoRA trained for a clean `JPAF_CELPAINT` look: controlled celpaint shading, clear linework, restrained colors, lived-in backgrounds, and low-density unreadable surface marks on signs, screens, papers, and labels.

- Hugging Face model repo: https://huggingface.co/Komorebi1995/krea2-raw-jpaf-celpaint-lora
- GitHub project repo: https://github.com/Hana19951208/krea2-raw-jpaf-celpaint-lora
- Trigger: put `JPAF_CELPAINT.` at the start of the prompt.
- Recommended checkpoint: `krea2_raw_jpaf_celpaint_full_v1_000000750.safetensors`
- Recommended strength: `0.8`
- Backup checkpoint: `krea2_raw_jpaf_celpaint_full_v1_000001000.safetensors`
- Backup strength: `0.6`

## Files

| Label | File | Suggested strength | Notes |
|---|---|---:|---|
| step_750 | `krea2_raw_jpaf_celpaint_full_v1_000000750.safetensors` | `0.8` | Best overall balance. |
| step_1000 | `krea2_raw_jpaf_celpaint_full_v1_000001000.safetensors` | `0.6` | Backup, stable and slightly softer. |
| step_1250 | `krea2_raw_jpaf_celpaint_full_v1_000001250.safetensors` | `0.6` | Usable, but darker. |
| step_1500_final | `krea2_raw_jpaf_celpaint_full_v1.safetensors` | `0.6` | Final checkpoint; loads correctly, but not the default recommendation. |

## ComfyUI Turbo validation chain

The validation images were generated locally on Krea2 Turbo with:

```text
UNETLoader: krea2_turbo_fp8_scaled.safetensors
CLIPLoader: qwen3vl_4b_fp8_scaled.safetensors, type=krea2, device=default
VAELoader: qwen_image_vae.safetensors
LoraLoaderModelOnly: strength_model as listed above
ConditioningZeroOut negative
EmptyLatentImage: 1280x720
KSampler: euler/simple, steps=8, cfg=1, denoise=1
```

The full validation matrix covered 8 prompts x base + step_750/1000/1250/1500_final at strengths 0.6/0.8/1.0 = 104 images. Result: `CONDITIONAL_PASS`.

## Selected validation images

### Base reference

<img src="images/base_val_05_two_person_interaction.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of two coworkers sharing lunch in a small back room, lunch boxes, tools, a receipt pad with subtle decorative lines, relaxed body language, layered props, soft overhead light, restrained celpaint shading.
```

### step_750, strength 0.8

<img src="images/step_750_strength_0_8_val_05_two_person_interaction.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of two coworkers sharing lunch in a small back room, lunch boxes, tools, a receipt pad with subtle decorative lines, relaxed body language, layered props, soft overhead light, restrained celpaint shading.
```

### step_1000, strength 0.6

<img src="images/step_1000_strength_0_6_val_05_two_person_interaction.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of two coworkers sharing lunch in a small back room, lunch boxes, tools, a receipt pad with subtle decorative lines, relaxed body language, layered props, soft overhead light, restrained celpaint shading.
```

### step_1250, strength 0.6

<img src="images/step_1250_strength_0_6_val_05_two_person_interaction.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of two coworkers sharing lunch in a small back room, lunch boxes, tools, a receipt pad with subtle decorative lines, relaxed body language, layered props, soft overhead light, restrained celpaint shading.
```

### step_1500_final, strength 0.6

<img src="images/step_1500_final_strength_0_6_val_05_two_person_interaction.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of two coworkers sharing lunch in a small back room, lunch boxes, tools, a receipt pad with subtle decorative lines, relaxed body language, layered props, soft overhead light, restrained celpaint shading.
```

### Generalization: new profession

<img src="images/step_750_strength_0_8_val_08_new_profession.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of an airport security assistant helping a traveler arrange belongings at a checkpoint, trays, a small screen with an unreadable dark interface, soft fluorescent light, natural poses, detailed props, restrained color palette.
```

### Generalization: empty street

<img src="images/step_750_strength_0_8_val_07_empty_street.png" width="640">

Prompt:

```text
JPAF_CELPAINT. A 16:9 single-frame celpaint scene of an empty residential street in early morning, parked scooters, closed shutters, a notice board with subtle glyph-like marks, quiet air, clean edges, layered urban details, no central character.
```

## Full matrix contact sheet

<img src="images/validation_matrix_contact_sheet.jpg" width="1000">

## Notes

- Higher strengths and later checkpoints tend to darken the image and increase fixed-pose / fixed-face pressure.
- Avoid prompts that ask for readable text, logos, watermarks, brand names, or blank signs/papers.
- Use low-density unreadable surface language such as `faint decorative marks`, `loose unreadable strokes`, or `subtle glyph-like marks`.

## License

License is `other` pending upstream base model and dataset constraints. Use only in accordance with the licenses of Krea2 Raw / Krea2 Turbo and any upstream assets.
