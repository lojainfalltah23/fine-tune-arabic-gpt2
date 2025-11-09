# Fine-Tuning GPT-2 for Arabic News Dataset

This project fine-tunes GPT-2 on a curated Arabic news dataset to enhance Arabic text generation quality, context relevance, and model understanding of Arabic linguistic structure.

## Objective
- Adapt GPT-2 for Arabic news text generation.
- Improve contextual relevance and fluency in Arabic text.

## Dataset
- Source: Arabic News Articles (BBC, CNN Arabic, Al Jazeera, RT Arabic, Euronews Arabic)
- Preprocessing applied:
  - HTML removal
  - emoji / symbols removal
  - Arabic text normalization

## Model
- Model Base: riotu-lab/ArabianGPT-01B
- Framework: Hugging Face Transformers
- Training: Fine-tuning with optimized hyperparameters (lr, epochs, batch size)

## Results
| Epoch | Training Loss | Validation Loss |
|-------|---------------|-----------------|
| 1     | 4.0866        | 3.9923          |
| 2     | 3.8555        | 3.9086          |
| 3     | 3.7504        | 3.8910          |



