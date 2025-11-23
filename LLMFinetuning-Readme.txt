LLM Fine-Tuning — Teach Your Model Something It Doesn’t Know 💡

What if we could take a language model… and teach it something new that it has never seen before?

In this project, we take a pre-trained LLM and fine-tune it using a custom dataset — giving it new knowledge that we define.

Fine-tuning allows us to “rewrite reality” inside the model. We can make it believe things the original creators never intended — and that’s exactly what this project demonstrates.

What’s Inside 🎁

LLM_Fine_Tuning.ipynb
A full Jupyter Notebook containing the entire workflow — loading the model, preparing data, training, testing, and saving your fine-tuned version.

dataset.json
Custom dataset in prompt → completion format, used to teach the model new concepts.

Topics Covered 📚

This project uses Hugging Face Transformers, PEFT, and LoRA to perform efficient fine-tuning.

We cover:

Dataset preparation

Tokenization

LoRA configuration

Parameter-efficient fine-tuning

Saving a custom model

Testing the fine-tuned results

Quickstart ⚙️
Clone the repo:

git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO

Create your Conda environment (I used Anaconda instead of WSL

conda create -n llm python=3.12
conda activate ll

Install dependencies:
pip install transformers datasets accelerate torch torchvision peft jupyter pillow

Start JupyterLab:
jupyter lab

Open the notebook and follow the workflow.

Inference Code (Updated) 🚨

Use this to generate output with your fine-tuned model:

from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import PeftModel, PeftConfig

path = "./my-qwen"

config = PeftConfig.from_pretrained(path)
base = AutoModelForCausalLM.from_pretrained(config.base_model_name_or_path, trust_remote_code=True)
model = PeftModel.from_pretrained(base, path)

tokenizer = AutoTokenizer.from_pretrained(path, trust_remote_code=True)

inputs = tokenizer("Your test prompt here", return_tensors="pt").to(model.device)

output = model.generate(
    input_ids=inputs["input_ids"],
    attention_mask=inputs["attention_mask"]
)

print(tokenizer.

Run It! 🏃‍♂️➡️

Inside the notebook, you will:

Load the base model: Qwen/Qwen2.5-3B-Instruct

Inspect its default behavior

Train it with LoRA using your dataset

Save the fine-tuned model

Load it back and run inference

Credits 💳

Dataset created with ChatGPT

Workflow inspired by Mariya Sha’s tutorial

Base model: Qwen 2.5 (3B parameters)decode(output[0]))



):

