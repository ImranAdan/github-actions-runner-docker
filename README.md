# GitHub Actions Self-Hosted Runner (Docker)

A Docker image for running GitHub Actions self-hosted runners with common DevOps tools pre-installed.

## Features

- **Multi-architecture support** - Works on both AMD64 and ARM64 (Apple Silicon)
- **Pre-installed tools** - All common CI/CD tools ready to use
- **Easy setup** - Just provide a GitHub token and run
- **Ephemeral or persistent** - Run as needed or keep always-on

## Pre-installed Tools

| Category | Tools |
|----------|-------|
| **Core** | git, curl, jq, unzip, wget |
| **Python** | python3, pip, yamllint, gitlint, pytest |
| **Infrastructure** | terraform, kubectl, aws-cli, eksctl |
| **GitOps** | flux, helm |
| **Kubernetes** | kubeconform, kyverno-cli |
| **CI/CD** | actionlint, trivy (security scanner) |
| **Docker** | docker-cli (via socket mount) |
| **GitHub** | gh (GitHub CLI) |

## Quick Start

### 1. Get a GitHub Token

You need one of:
- **Personal Access Token (PAT)** with `repo` scope - [Create here](https://github.com/settings/tokens/new?scopes=repo)
- **Runner Registration Token** - Get from your repo's Settings → Actions → Runners → New self-hosted runner

### 2. Build the Image

```bash
docker build -t github-actions-runner .
```

### 3. Run the Runner

**Option A: Using docker-compose (Recommended)**

```bash
# Create .env file
cp .env.example .env

# Edit .env and add your GITHUB_TOKEN and repository
vim .env

# Start the runner
docker-compose up -d

# View logs
docker-compose logs -f
```

**Option B: Direct docker run**

```bash
docker run -d \
  --name github-runner \
  -e GITHUB_TOKEN=your-token-here \
  -e GITHUB_REPOSITORY=owner/repo \
  -e RUNNER_NAME=my-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  github-actions-runner
```

### 4. Verify Registration

Check the runner appears in your repository:
`https://github.com/<owner>/<repo>/settings/actions/runners`

## Configuration

| Environment Variable | Required | Default | Description |
|---------------------|----------|---------|-------------|
| `GITHUB_TOKEN` | Yes | - | PAT with `repo` scope or runner registration token |
| `GITHUB_REPOSITORY` | No | - | Target repository (e.g., `owner/repo`) |
| `RUNNER_NAME` | No | `docker-runner` | Name shown in GitHub |
| `RUNNER_LABELS` | No | `self-hosted,Linux,docker` | Comma-separated labels |

## Using in Workflows

Update your workflow to use the self-hosted runner:

```yaml
jobs:
  build:
    runs-on: self-hosted  # or use specific labels: [self-hosted, Linux]
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: echo "Running on self-hosted runner!"
```

## Docker-in-Docker Support

The runner mounts the host's Docker socket to enable:
- Building Docker images
- Running containers for testing
- Security scanning with Trivy

```yaml
jobs:
  build:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t myapp .
```

**Note:** Ensure the Docker socket is accessible. On some systems you may need to adjust permissions.

## Tool Versions

The Dockerfile uses specific versions for reproducibility. Update the `ARG` values at the top of the Dockerfile to change versions:

```dockerfile
ARG RUNNER_VERSION=2.321.0
ARG TERRAFORM_VERSION=1.9.8
ARG KUBECTL_VERSION=1.32.0
ARG HELM_VERSION=3.16.3
# ... etc
```

## Updating the Runner

```bash
# Rebuild with latest versions
docker-compose build --no-cache

# Restart
docker-compose down
docker-compose up -d
```

## Stopping the Runner

```bash
# Using docker-compose
docker-compose down

# Using docker directly
docker stop github-runner
docker rm github-runner
```

The runner will automatically deregister from GitHub when stopped gracefully.

## Running Multiple Runners

To run multiple runners, use different names:

```bash
# Runner 1
docker run -d --name runner-1 \
  -e GITHUB_TOKEN=$TOKEN \
  -e RUNNER_NAME=runner-1 \
  github-actions-runner

# Runner 2
docker run -d --name runner-2 \
  -e GITHUB_TOKEN=$TOKEN \
  -e RUNNER_NAME=runner-2 \
  github-actions-runner
```

## Troubleshooting

### Runner not appearing in GitHub
- Check logs: `docker logs github-runner`
- Verify token is valid and has correct permissions
- Registration tokens expire in 1 hour

### Docker commands failing inside jobs
- Ensure Docker socket is mounted: `-v /var/run/docker.sock:/var/run/docker.sock`
- Check Docker daemon is running on host
- Verify socket permissions

### Permission denied errors
- The runner runs as non-root user `runner`
- For Docker socket access, the container adds the user to the docker group
- On some systems, you may need to run: `sudo chmod 666 /var/run/docker.sock`

### Jobs stuck in "Queued"
- Ensure runner is online and listening
- Check that workflow `runs-on` labels match runner labels
- Verify runner isn't already processing another job

## Security Considerations

- **Token storage**: The GitHub token is only used for registration and not stored permanently
- **Secrets**: GitHub Actions secrets are injected at runtime, not stored in the image
- **Docker socket**: Mounting the Docker socket gives the runner full Docker access - use with caution in multi-tenant environments

## License

MIT License - Feel free to use and modify as needed.
