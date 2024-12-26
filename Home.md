## How to push to docker hub

### From GitHub Actions

https://github.com/daido1976/aws-lambda-function-url-emulator/actions/workflows/publish.yaml

### From local

```sh
docker login -u daido1976
docker build -t daido1976/aws-lambda-function-url-emulator .
docker push daido1976/aws-lambda-function-url-emulator

# Multi-platform support
docker buildx create --use
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 -t daido1976/aws-lambda-function-url-emulator --push .
```