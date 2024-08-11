```bash
docker buildx build \
    -f scripts/alpine.Dockerfile \
    --platform linux/amd64,linux/arm64 \
    --target http-server-image \
    --tag jdrouet/pcloud-http-server:latest \
    --tag jdrouet/pcloud-http-server:alpine \
    --tag jdrouet/pcloud-http-server:0.2.3 \
    --tag jdrouet/pcloud-http-server:0.2.3-alpine \
    --tag jdrouet/pcloud-http-server:0.2 \
    --tag jdrouet/pcloud-http-server:0.2-alpine \
    --push .

docker buildx build \
    -f scripts/debian.Dockerfile \
    --platform linux/amd64,linux/arm64,linux/arm/v7 \
    --target http-server-image \
    --tag jdrouet/pcloud-http-server:debian \
    --tag jdrouet/pcloud-http-server:0.2.3-debian \
    --tag jdrouet/pcloud-http-server:0.2-debian \
    --push .
```