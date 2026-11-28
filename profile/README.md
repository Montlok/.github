## Montlok

We build language models for traditional Mongolian and runtimes for quantitative trading.

### Models

Weights are published on [Hugging Face](https://huggingface.co/Montlok) under Apache-2.0.

| Model | Languages | Parameters | Summary |
|---|---|---|---|
| [DoL-1.5-Flash](https://huggingface.co/Montlok/DoL-1.5-Flash) | Traditional Mongolian, Chinese | 1.9B | Base language model built on a two-stage Recurrent Depth Transformer, continued from the DoL-1.2-OCR language core |
| [DoL-1.2-Base](https://huggingface.co/Montlok/DoL-1.2-Base) | Traditional Mongolian | 969M | Base language model combining MLA, Mamba-3 and a shared recurrent block |

### Corpus access

If you need the corpus, please contact the owner, [@KeikaJames](https://github.com/KeikaJames).

### Code

- [montlok.cpp](https://github.com/Montlok/montlok.cpp): a CPU runtime for quantitative trading models. PyTorch, scikit-learn, LightGBM and XGBoost models become one `.montlok` file that runs in-process from Python, Rust, C++ or the command line.

### Research areas

- Traditional Mongolian language technology: recognition with vision-language models, translation into Chinese and English, and orthography
- Efficient model training under limited compute
- Quantitative trading systems
