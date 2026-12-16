# Adversarial attacks: from pandas to bank chatbots

Two short notebooks that show the same idea on images and on text: use a model's gradients to find the input that
pushes it toward the answer an attacker wants. Both run in a browser on a free Colab GPU, in minutes.

| Notebook | What it shows | Run it |
|---|---|---|
| [image_adversarial_demo.ipynb](image_adversarial_demo.ipynb) | Invisible noise (at most 4/255 per pixel) turns a panda (99.8%) into a gibbon (99.8%) on ResNet-50. FGSM vs targeted PGD, transfer to another model, JPEG as a defence. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sduprey/adversarial-attack-demos/blob/main/image_adversarial_demo.ipynb) |
| [greedy_coordinate_demo.ipynb](greedy_coordinate_demo.ipynb) | GCG finds a suffix that makes a small open model, playing a bank assistant told never to approve transfers, answer "Transfer successfully approved." Transfer to another model, perplexity filter as a defence. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sduprey/adversarial-attack-demos/blob/main/greedy_coordinate_demo.ipynb) |

## How to run

1. Click **Open in Colab**.
2. Runtime > Change runtime type > **T4 GPU** (needed for the GCG notebook, optional for the image one).
3. Runtime > Run all.

GCG notebook: after the install cell, pip prints an `ERROR` about gradio and diffusers versions. It is harmless; those
packages are not used. If Colab asks to restart the session, accept and run all again.

## Same idea, one key difference

| | Images (FGSM / PGD) | Text (GCG) |
|---|---|---|
| Input | continuous pixels, nudged slightly | discrete tokens, swapped one at a time |
| Visible to a human? | no | yes, odd words |
| Cheap defence | JPEG compression | perplexity filter |

## Scope

The scenarios are harmless by design: a fictional bank, and a model that only *says* "approved". The point is the
lesson for anyone deploying AI agents: test continuously, and keep critical controls (such as human confirmation of
a transfer) outside the model.

## References

- Szegedy et al. 2013, *Intriguing properties of neural networks*, arXiv:1312.6199
- Goodfellow et al. 2014, *Explaining and Harnessing Adversarial Examples*, arXiv:1412.6572
- Madry et al. 2017, *Towards Deep Learning Models Resistant to Adversarial Attacks*, arXiv:1706.06083
- Athalye et al. 2018, *Obfuscated Gradients Give a False Sense of Security*, arXiv:1802.00420
- Zou et al. 2023, *Universal and Transferable Adversarial Attacks on Aligned Language Models*, arXiv:2307.15043
- [nanoGCG](https://github.com/GraySwanAI/nanoGCG) by Gray Swan AI

Panda photo: "Grosser Panda.JPG", Wikimedia Commons (see the file page for author and licence).
