# 🤖 Fine-Tuned LLM Chatbot (Mistral 7B + LoRA)

Fine-tune Mistral 7B on your own custom Q&A dataset using LoRA (Low-Rank Adaptation) — fast, memory-efficient, and runs on a free Google Colab GPU.

---

## 📁 Project Structure

```
finetune-llm-chatbot/
├── data/
│   └── sample_qa.json          # Your custom Q&A training data
├── scripts/
│   ├── train.py                # Fine-tuning script (LoRA + Mistral 7B)
│   ├── inference.py            # Chat with your fine-tuned model
│   └── prepare_data.py         # Format and validate your dataset
├── notebooks/
│   └── finetune_colab.ipynb    # Google Colab notebook (recommended)
├── requirements.txt
└── README.md
```

---

## 🚀 Quickstart

### 1. Clone & Install
```bash
git clone https://github.com/YOUR_USERNAME/finetune-llm-chatbot.git
cd finetune-llm-chatbot
pip install -r requirements.txt
```

### 2. Prepare Your Data
Edit `data/sample_qa.json` with your own Q&A pairs:
```json
[
  { "question": "What is your return policy?", "answer": "You can return any item within 30 days." },
  { "question": "How do I reset my password?", "answer": "Click 'Forgot Password' on the login page." }
]
```

### 3. Format the Dataset
```bash
python scripts/prepare_data.py
```

### 4. Fine-Tune the Model
```bash
python scripts/train.py
```
> 💡 Recommended: Use the Colab notebook for free GPU access.

### 5. Chat with Your Model
```bash
python scripts/inference.py
```

---

## ☁️ Google Colab (Recommended)

Open `notebooks/finetune_colab.ipynb` in Google Colab with a **T4 GPU** (free tier works!).

---

## ⚙️ Key Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `model_name` | `mistralai/Mistral-7B-v0.1` | Base model |
| `lora_r` | `16` | LoRA rank (higher = more capacity) |
| `lora_alpha` | `32` | LoRA scaling factor |
| `num_epochs` | `3` | Training epochs |
| `batch_size` | `4` | Per-device batch size |
| `learning_rate` | `2e-4` | Learning rate |

---

## 📚 Tech Stack

- [Mistral 7B](https://huggingface.co/mistralai/Mistral-7B-v0.1) — Base model
- [LoRA / PEFT](https://github.com/huggingface/peft) — Efficient fine-tuning
- [Transformers](https://github.com/huggingface/transformers) — Model loading & training
- [TRL](https://github.com/huggingface/trl) — SFTTrainer for instruction tuning
- [BitsAndBytes](https://github.com/TimDettmers/bitsandbytes) — 4-bit quantization

---

## 📄 License

MIT
