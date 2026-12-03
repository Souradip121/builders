---
title: "Free GPU hours for students, compared (Dec 2026)"
---

# Free GPU hours for students, compared (Dec 2026)

Six ways to train or run models without buying a GPU. Limits checked on the official pages on 3 Dec 2026. Free tiers change often: check the page before a long run. Prices in USD as listed (no rupee conversion).

| # | Option | GPU | Free limit | Catch | Paid step-up |
|---|---|---|---|---|---|
| 1 | [Kaggle Notebooks](https://www.kaggle.com/docs/notebooks) | 1× P100 or 2× T4 (TPU v3-8 too) | Free; 12 h per GPU session (9 h TPU); weekly GPU quota shown in your settings | Queue at busy times; 20 min idle ends an interactive session | Colab Pro / Pro+ subscribers get +15 / +30 GPU h a week on Kaggle |
| 2 | [Google Colab](https://colab.research.google.com/) | Varies over time | Free, but Colab doesn't publish limits and doesn't guarantee GPUs | Runtimes can end; usage limits fluctuate | Paid plans and compute units (price on the signup page) |
| 3 | [SageMaker Studio Lab](https://studiolab.sagemaker.aws/) | GPU instance | Free: GPU up to 4 h at a time, 4 h per 24 h; CPU 8 h per 24 h; 15 GB storage, 16 GB RAM | Instances aren't guaranteed | None (move to SageMaker) |
| 4 | [Modal](https://modal.com/pricing) | T4 to H100 | Starter plan: $30 of compute free every month | Billed per second after that | T4 $0.000150/s (≈ $0.54/h), A100 40 GB ≈ $2.19/h, H100 ≈ $4.29/h; grad students and labs can apply for up to $10k (modal.com/academics) |
| 5 | [Lightning AI](https://lightning.ai/pricing) | T4 to H200 | Up to 50 free GPU hours ("prices vary"); 1 free Studio that restarts every 4 h; no credit card | Free plan: up to 2 concurrent GPUs | T4 from $0.55/h, A100 40 GB $2.19/h |
| 6 | [Hugging Face ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) | Half or full NVIDIA RTX Pro 6000 Blackwell | Free account: 5 min of GPU a day; host up to 2 ZeroGPU Spaces (verified email, account 30+ days old) | Gradio Spaces only; it's for demos, not training | PRO $9/month: 40 min a day (8×), top queue priority, 10 Spaces |

## How to start (15 minutes)
1. **Kaggle:** sign up, create a notebook, then Settings > Accelerator > GPU. Your remaining GPU quota shows in the notebook settings.
2. **Colab:** open colab.research.google.com, Runtime > Change runtime type > GPU. Save checkpoints to Google Drive so a disconnect doesn't cost you the run.
3. **Studio Lab:** sign up at studiolab.sagemaker.aws, pick the GPU compute type, start the runtime and work in JupyterLab.
4. **Modal:** `pip install modal`, `modal setup`, then put `gpu="T4"` on a function.
5. **ZeroGPU:** create a Gradio Space, pick ZeroGPU hardware, and decorate your GPU function with `@spaces.GPU`.

## Which one, when
- Learning PyTorch or doing course assignments: Kaggle or Colab.
- A training run of several hours: Kaggle (12 h sessions).
- An API, batch job or scheduled script: Modal.
- A demo for your resume that anyone can click: Hugging Face ZeroGPU.

## Sources (checked 3 Dec 2026)
- https://www.kaggle.com/docs/notebooks
- https://research.google.com/colaboratory/faq.html
- https://docs.aws.amazon.com/sagemaker/latest/dg/studio-lab-overview.html
- https://modal.com/pricing
- https://lightning.ai/pricing
- https://huggingface.co/docs/hub/spaces-zerogpu
- https://huggingface.co/pricing

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
