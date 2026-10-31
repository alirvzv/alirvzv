<div align="center">

<img src="./assets/flame.svg" width="130" alt="pixel flame" />

# alirvzv

**I make ML run fast on hardware that shouldn't be able to.**

</div>

---

## // shole 🔥 شعله

An ML framework for **Salam** — a Persian programming language — built from zero. Not a port. Not a copy.
House rule: no speedup gets in without a benchmark.

Real MNIST, vs the standard-library baseline:

| workload | shole | baseline | speedup |
|---|---|---|---|
| MLP training | 5.04s | 16.01s | **3.17×** |
| CNN training | 65.49s | 133.82s | **2.04×** |

Accuracy went *up* too: 0.9723 / 0.9837.

Under the hood: tiled GEMM (AVX2 + FMA), int8 VNNI kernels, AOT compilation, transformer blocks, tokenizer.
Decode speed on CPU: **16.9 tok/s**, measured.

## // locked 🔒

<img src="./assets/kheradz-robot.svg" width="60"> **kheradz** — ??? · unlocks later

<img src="./assets/sintra-network.svg" width="60"> **sintra** — ??? · unlocks later

## // contact

Open an issue or a discussion. That's it. That's the contact section.

---

یه خط فارسی: شعله رو ببین؛ بقیه‌ش توضیح اضافه‌ست.
