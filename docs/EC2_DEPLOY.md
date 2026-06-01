# EC2 Deployment Runbook

This runbook deploys DataQuery Agent on one EC2 instance with Docker Compose.

## 1. Security Group

Open inbound:

- `22/tcp` from your IP for SSH
- `80/tcp` from anywhere for the demo UI

Keep `8000`, `3307`, `9201`, `6335`, `6380`, and `5433` closed publicly unless you are debugging temporarily.

## 2. Install Docker

Amazon Linux 2023:

```bash
sudo dnf update -y
sudo dnf install -y docker git
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
newgrp docker
docker --version
docker compose version
```

Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
docker --version
docker compose version
```

## 3. Clone And Configure

```bash
git clone <your-repo-url> dataquery-agent
cd dataquery-agent
cp .env.example .env
nano .env
```

Set:

```bash
GEMINI_API_KEY=your_key
```

## 4. Download Embedding Model

```bash
python3 -m pip install --user huggingface-hub
~/.local/bin/huggingface-cli download BAAI/bge-large-en-v1.5 --local-dir docker/embedding/bge-large-en-v1.5
```

## 5. Start Services

```bash
docker compose up -d --build
docker compose ps
```

Watch backend startup:

```bash
docker compose logs -f dq-backend
```

## 6. Build Retrieval Knowledge

Run this once after MySQL, Elasticsearch, Qdrant, and the embedding service are healthy:

```bash
docker compose run --rm dq-backend python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml
```

Restart backend after indexing:

```bash
docker compose restart dq-backend
```

## 7. Verify Demo

```bash
curl http://localhost:8000/health
```

Open:

```text
http://<EC2_PUBLIC_IP>/
```

Try:

```text
What are the total sales by region?
Top 5 customers by order amount
Monthly revenue trend for Electronics in the South
```

## 8. Maintenance

```bash
docker compose ps
docker compose logs -f dq-backend
docker compose logs -f dq-frontend
docker compose pull
docker compose up -d --build
```

To rebuild the knowledge base after schema/data changes:

```bash
docker compose run --rm dq-backend python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml
docker compose restart dq-backend
```
