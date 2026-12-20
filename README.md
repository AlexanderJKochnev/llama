# llama
llama for qwen4

# 1. Проверяем, что оба LoRA-адаптера активны и подключены с весом 1.0
    curl -s http://localhost:8080/lora-adapters

# 2. Делаем первый тестовый запрос на русский перевод (без долгих рассуждений)
curl -s http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen4-35b-a3b",
    "messages": [
      {"role": "system", "content": "Ты технический переводчик. Переводи точно на русский язык."},
      {"role": "user", "content": "Intense, concentrated and deep ruby-colored, this wine offers elegant, complex aromas of red fruits. In the mouth it is rich and dense, but harmonious, with sweet, balanced tannins. The wine has a long finish with a depth and structure that ensure its extraordinary longevity."}
    ],
    "temperature": 0.1,
    "chat_template_kwargs": {"enable_thinking": false}
  }'

# 3. Смотрим реальный расход VRAM и RAM после прогрева
nvidia-smi --query-gpu=memory.used,memory.total --format=csv
docker stats --no-stream qwen4-llama-server
