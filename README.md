# 🚀 Project 06: Self-Hosted n8n & Local Ollama Node

> **Track 2:** Intelligent Automation with n8n  
> **Philosophy:** Pragmatic Power-User (Walking Skeleton First, Zero Enterprise Bloat)  
> **Stack:** Docker Compose, n8n, Ollama (Local LLM), PowerShell

## 📖 Project Overview
This project transforms a local Windows machine into a private, automated AI backend. By running **n8n** (a visual workflow engine) inside Docker and connecting it to **Ollama** (running natively on the host), we bypass cloud API costs and privacy concerns. 

The result is a custom, local API endpoint that accepts web requests, sends the prompt to a local GPU, and returns the AI's response as structured JSON.

---

## 🔄 Architecture & Flow Process
The core challenge of this project is bridging the gap between a Dockerized container and the native Windows host. Here is the data flow:

```mermaid
flowchart LR
    %% Define Environments
    subgraph ClientEnv ["💻 Client Environment"]
        Client["PowerShell / External App"]
    end

    subgraph DockerEnv ["📦 Docker Container (n8n)"]
        Webhook["1. Webhook Node"]
        HTTP["2. HTTP Request Node"]
        Respond["3. Respond to Webhook"]
        Webhook --> HTTP
        HTTP --> Respond
    end

    subgraph HostEnv ["🖥️ Native Windows Host"]
        Ollama["4. Ollama (GTX 1660 Ti)"]
    end

    %% Define Data Flow
    Client -- "HTTP POST\n(localhost:5679)" --> Webhook
    HTTP -- "HTTP POST\n(host.docker.internal:11434)" --> Ollama
    Ollama -- "JSON Response" --> HTTP
    Respond -- "HTTP 200 OK\n(JSON Answer)" --> Client

    %% Styling
    classDef client fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef docker fill:#fff3e0,stroke:#ff9800,stroke-width:2px;
    classDef host fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;
    
    class Client client;
    class Webhook,HTTP,Respond docker;
    class Ollama host;
```

---

## 🛠️ The n8n Workflow
The visual workflow consists of three simple nodes:
1. **Webhook Node:** Listens for incoming `POST` requests at `/webhook/ai-ask`.
2. **HTTP Request Node:** Sends a POST request to `http://host.docker.internal:11434/api/generate` with the JSON payload (including `"stream": false` to ensure a single JSON object is returned).
3. **Respond to Webhook Node:** Formats the final response into clean JSON: `{"answer": "{{ $json.response }}", "model": "{{ $json.model }}"}`.

---

## 🧗 Obstacles Conquered & Key Realizations

### 1. The Port Reservation Error (Windows Hyper-V)
*   **Problem:** Docker failed to bind to port `5678` with a "forbidden by its access permissions" error.
*   **Cause:** Windows Hyper-V / WinNAT secretly reserved that port range.
*   **Fix:** Pivoted to host port `5679` (mapping `5679:5678`).

### 2. The `ERR_EMPTY_RESPONSE` (Blank Screen)
*   **Problem:** Browser couldn't connect to n8n even though the container was running.
*   **Cause:** `N8N_HOST=localhost` caused n8n to bind *only* to the container's internal loopback.
*   **Fix:** Changed to `N8N_HOST=0.0.0.0` (listen on all interfaces) and updated the `WEBHOOK_URL`.

### 3. The Docker Bridge
*   **Realization:** Inside a Docker container, `localhost` means the container itself. 
*   **Fix:** Used `extra_hosts: - "host.docker.internal:host-gateway"` in `docker-compose.yml` to punch a secure tunnel back to the Windows host, allowing n8n to talk to Ollama.

### 4. The n8n Webhook 404 (Test vs. Production)
*   **Problem:** Calling the webhook URL returned a 404.
*   **Realization:** n8n has two URLs: **Test** (`/webhook-test/`) and **Production** (`/webhook/`). The production URL only works if the workflow is **Published** (new UI) or **Active** (old UI).

### 5. PowerShell `curl.exe` Quoting Nightmare
*   **Problem:** PowerShell threw `curl: (3) URL rejected` because it hates backslash escaping (`\"`) and treats spaces inside JSON as separate commands.
*   **Fix:** Switched to native `Invoke-RestMethod` to send the JSON payload cleanly, or wrapped the curl payload in single quotes (`'`).

### 6. The Stray `=` Signs
*   **Problem:** The output was `=Kuala Lumpur` instead of `Kuala Lumpur`.
*   **Fix:** Removed the `=` inside the JSON quotes in the Respond node. n8n expressions only need double curly braces: `"answer": "{{ $json.response }}"`.

### 💡 The Ultimate Realization: n8n is just Visual HTTP
n8n isn't magic, and these nodes aren't unique to n8n. Webhooks and HTTP Requests are the universal language of the internet. n8n is simply a visual wrapper that writes and executes the exact same code you would write in Python/VS Code. The only difference is the trigger mechanism and the DNS address (`host.docker.internal` instead of `localhost`).

---

## 🚦 How to Test
Once the n8n workflow is published, you can trigger the private AI backend directly from PowerShell:

```powershell
Invoke-RestMethod -Uri "http://localhost:5679/webhook/ai-ask" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"question":"What is the capital of Malaysia in 3 words?"}'
```

**Expected Output:**
```text
answer        model
------        -----
Kuala Lumpur  qwen2.5-coder:3b
```
