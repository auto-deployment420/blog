---
title: Coder + VS Code extension + Code server (Browser) + Jekyll (setup via
  CasaOS docker)
date: 2026-12-11 12:45:41 +0000
layout: post
categories:
  - server
tags:
  - server
  - deploy
  - jekyll
  - coder
permalink: /coder_vscode_codeserver_jekyll/
---

### build local docer coder image that support new node for VS code 

```bash
cd ~/coder-build
cat > Dockerfile <<'EOF'
FROM ghcr.io/coder/coder:latest AS coder

FROM debian:bookworm-slim
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      curl ca-certificates git openssh-client procps unzip \
      ruby-full build-essential zlib1g-dev \
    && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y nodejs \
    && gem install jekyll bundler --no-document \
    && curl -fsSL https://code-server.dev/install.sh | sh -s -- --method=standalone --prefix=/usr/local \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 1000 -s /bin/bash coder
COPY --from=coder /opt/coder /opt/coder
USER coder
WORKDIR /home/coder
ENTRYPOINT ["/opt/coder", "server"]
EOF
docker build -t coder-codeserver:local . 2>&1 | tail -30

```

### docker-compose.yml to be imported in CASAOS or run from terminal

```yaml
services:
  coder:
    image: coder-codeserver:local
    networks: [coder-net]
    build:
      context: /root/coder-build
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
    ports:
      - "7080:7080"
    environment:
      CODER_PG_CONNECTION_URL: "postgresql://coder:your-password@database/coder?sslmode=disable"
      CODER_HTTP_ADDRESS: "0.0.0.0:7080"
      CODER_ACCESS_URL: "https://coder.debase.nl"
    volumes:
      - /DATA/AppData/big-bear-coder/home:/home/coder
  database:
    image: postgres:16
    restart: unless-stopped
    networks: [coder-net]
    environment:
      POSTGRES_USER: coder
      POSTGRES_PASSWORD: your-password
      POSTGRES_DB: coder
    volumes:
      - /DATA/AppData/big-bear-coder/db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U coder -d coder"]
      interval: 5s
      timeout: 5s
      retries: 10
networks:
  coder-net:
```

### coder template 

```hcl
terraform {
  required_providers {
    coder = {
      source = "coder/coder"
    }
    null = {
      source = "hashicorp/null"
    }
  }
}

data "coder_provisioner" "me" {}
data "coder_workspace" "me" {}

resource "coder_agent" "main" {
  arch = data.coder_provisioner.me.arch
  os   = "linux"
  dir  = "/home/coder"

  startup_script = <<-EOT
    mkdir -p /home/coder/projects
    nohup code-server --auth none --bind-addr 127.0.0.1:13337 /home/coder/projects > /tmp/code-server.log 2>&1 &
  EOT

  metadata {
    display_name = "RAM Usage"
    key          = "0_ram_usage"
    script       = "coder stat mem"
    interval     = 10
    timeout      = 1
  }
}

resource "coder_app" "code-server" {
  agent_id     = coder_agent.main.id
  slug         = "code-server"
  display_name = "code-server"
  url          = "http://localhost:13337/?folder=/home/coder/projects"
  icon         = "/icon/code.svg"
  subdomain    = false
  share        = "owner"

  healthcheck {
    url       = "http://localhost:13337/healthz"
    interval  = 5
    threshold = 10
  }
}

resource "null_resource" "agent" {
  count    = data.coder_workspace.me.start_count
  triggers = { token = coder_agent.main.token }

  provisioner "local-exec" {
    command = "setsid nohup sh -c \"$INIT_SCRIPT\" > /tmp/coder-agent.log 2>&1 &"
    environment = {
      CODER_AGENT_TOKEN = coder_agent.main.token
      INIT_SCRIPT       = replace(coder_agent.main.init_script, "https://coder.debase.nl", "http://localhost:7080")
    }
  }

  provisioner "local-exec" {
    when    = destroy
    command = "pkill -f '[c]oder.*agent' || true"
  }
}
```

### updating to latest npm & node 


```bash
cat >> ~/.bashrc <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
EOF

curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm alias default lts/*
node -v && npm -v
```

### install jekyll engine from VS code terminal as user 

```bash
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

gem install jekyll bundler
```
