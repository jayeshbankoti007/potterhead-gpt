# 🧙‍♂️ Potterhead GPT – Persona-Aligned Instruction-Tuned LLM

**Potterhead GPT** is a fine-tuned, multi-persona language model designed to simulate vivid, character-driven conversations. It supports both general knowledge questions and persona-specific responses that reflect the **tone, beliefs, and worldview** of iconic Harry Potter characters (e.g., Harry Potter, Snape) and public figures (e.g., Donald Trump, Kobe Bryant).

🔗 [Model on HuggingFace](https://huggingface.co/Jayeshbankoti/potterhead_gpt)  
🎥 [Demo Video](https://www.youtube.com/watch?v=3cg6PEYAMU0)

---

## ✨ Highlights

- 🎭 **Multi-Persona Simulation**: Fine-tuned to capture tone and character of both fictional and real-world personas.
- 📚 **Domain-Aware Pretraining**: Pretrained on all 7 Harry Potter books to ground the model in story-specific lore.
- 🧪 **Instruction Tuning**: 50K+ Q&A pairs spanning:
  - General QA
  - Persona QA (Harry, Snape, Dumbledore, etc.)
  - Celebrity QA (Trump, Kobe Bryant, David Goggins)
- ⚡ **Streaming Inference**: Real-time token generation with FastAPI backend and frontend decoder.
- 🧩 **Open Source Adapters**: HuggingFace-compatible LoRA adapters for quick replication or fine-tuning.

---

## 📦 Repository Structure
potterhead-gpt/
│
├── training_script/
│
├── inference/
│ └── chat_API.py # Streaming backend with FastAPI
│
├── requirements.txt
└── README.md
