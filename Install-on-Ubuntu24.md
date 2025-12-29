
```
#!/bin/bash

apt update
apt upgrade -y
apt install -y ca-certificates curl gnupg lsb-release

mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg


echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null


apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# verify docker install
#docker --version
#docker compose version

cd /root
git clone https://github.com/stefanpejcic/ct-clickhouse/
cd ct-clickhouse

# edit limits in env file
#nano .env

docker compose build && docker compose --profile api build

docker compose up -d

RATE_LIMIT_ENABLED=true RATE_LIMIT=60/minute docker compose --profile api up -d


```