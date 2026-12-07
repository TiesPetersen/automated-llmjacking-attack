# Initial setup

## Prerequisites
- Docker Desktop, installed and **running**.

## 1. Clone the repo

```bash
git clone <repo-url>
cd automated-llmjacking-attack
```

## 2. Start the lab

```bash
docker compose up -d
```

First load might take a while, since it will download some big images.

After it is done, check with:

```bash

# GIT BASH
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:4000/health/liveliness

# POWERSHELL
curl.exe -s -o NUL -w "%{http_code}`n" http://127.0.0.1:4000/health/liveliness
```



It should return `200` if everything is running fine.

## 3. Download a local model (once)

```bash
docker compose exec ollama ollama pull qwen2.5:0.5b
```

Should end with `success`. The model is saved in a Docker volume, so you only do this once.

## 4. Check it works

```bash
# GIT BASH
curl -s http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-1234" \
  -H "Content-Type: application/json" \
  -d '{"model":"lab-model","messages":[{"role":"user","content":"Reply with exactly: lab works"}],"max_tokens":20}'

# POWERSHELL
(irm http://127.0.0.1:4000/v1/chat/completions -Method Post -Headers @{Authorization="Bearer sk-1234"} -ContentType "application/json" -Body '{"model":"lab-model","messages":[{"role":"user","content":"Reply with exactly: lab works"}],"max_tokens":20}').choices[0].message.content 
```


You should get a JSON reply whose content is close to `lab works`. The gateway forwarded your prompt to the local model and returned the answer. Keep in mind that this model is really small and dumb, so it might not always answer correctly.

## Stop

Keep the database and model for next time:

```bash
docker compose down
```

Or, delete everything:
```bash
docker compose down -v
```