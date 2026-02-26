# runbook18

runbook18

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Run tests
npm test

# Start application
npm start
```

## 📦 Docker

```bash
# Build image
docker build -t runbook18 .

# Run container
docker run -p 3000:3000 runbook18
```

## 🔗 Endpoints

- `GET /` - Main endpoint
- `GET /health` - Health check

## 📊 CI/CD

This project uses GitHub Actions for CI/CD:

- **Test**: Runs on every push and PR
- **Build**: Builds Docker image on push to develop/main
- **Deploy**: Deploys to production on push to main

View the pipeline status in [GitHub Actions](https://github.com/ctc-sota-dev/runbook18/actions).

## 📝 Owner

Maintained by: group:default/graham

