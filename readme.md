install packages: 
sudo apt-get update
sudo apt-get install -y build-essential cmake git
pip install huggingface_hub hf_transfer --break-system-packages


transfer model: 
export HF_HUB_ENABLE_HF_TRANSFER=1

huggingface-cli download \
  unsloth/Qwen3.5-9B-GGUF \
  Qwen3.5-9B-Q4_K_M.gguf \
  --local-dir ./models


build llama.cpp: 
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
cmake -B build
cmake --build build --config Release -j$(nproc)




thinking mode: 
./build/bin/llama-cli \
  -m ../models/Qwen3.5-9B-Q4_K_M.gguf \
  --ctx-size 8192 \
  --chat-template-kwargs '{"enable_thinking":true}' \
  -cnv



Run the model:
Interactive chat:
bash./build/bin/llama-cli \
  -m ../models/Qwen3.5-9B-Q4_K_M.gguf \
  --ctx-size 8192 \
  -cnv
Single prompt (non-interactive):
bash./build/bin/llama-cli \
  -m ../models/Qwen3.5-9B-Q4_K_M.gguf \
  --ctx-size 8192 \
  -p "Write a Python function to reverse a string"
As an API server (OpenAI-compatible):
bash./build/bin/llama-server \
  -m ../models/Qwen3.5-9B-Q4_K_M.gguf \
  --ctx-size 8192 \
  --port 8000
Then call it like any OpenAI API:
bashcurl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3.5-9b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
