# Lumen for MOSS-Image

[**Report a bug / 提交问题**](https://github.com/bag3labo/MOSS-Lumen-Training/issues/new?template=bug_report.yml) · [Existing issues](https://github.com/bag3labo/MOSS-Lumen-Training/issues) · [Get v0.5 on Civitai](https://civitai.com/models/3089099?modelVersionId=3533482)

Use this tracker for issues with training, loading, or generating images with the Lumen LoKr for MOSS-Image. Reports in English or Chinese are welcome.

欢迎用中文或英文反馈训练报错、权重加载问题和出图异常。请写明复现步骤、预期结果和实际表现。提交前请删去密钥、私人路径和未公开的训练素材。

## What helps reproduce a bug

- **Training** — Include the trainer and version, base checkpoint, GPU and VRAM, and the step where the problem first appeared. A short, redacted config excerpt is enough.
- **Loading** — Include the exact base model filename, loader version, and any missing or unmatched keys. If the warning mentions `proj.qkv`, check whether the base uses fused QKV.
- **Generation** — If possible, compare the same prompt and seed with the adapter enabled and disabled. Include the sampler, steps, CFG, resolution, and adapter strength.

Issues are public. Check logs, workflow JSON, and image metadata for credentials and private paths before posting. Please keep training data and model files out of reports.

## Release reference

Bag3l Labo trained **Lumen v0.5** on **MOSS-Image Heal** and selected the **5,000-step** checkpoint. If you use the adapter on SFT, include the exact SFT variant in your report.

| Setting | Reference |
| --- | --- |
| Adapter | `Lumen_MOSS_Heal_5000.safetensors` |
| Type | Full-rank LoKr |
| Prompt prefix | `@lumen, anime style` |
| ComfyUI | Load LoRA (Model Only), strength 1.0 |
| Sampling | ER-SDE, simple, 25 steps, CFG 2.5 |

The adapter file inside the release archive has this SHA-256 digest.

```text
7ba15c454f6ff325a87661fb9cfeced9538a03043cf6c840270667ef2367141f
```
