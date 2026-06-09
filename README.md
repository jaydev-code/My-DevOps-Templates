	DevOps Templates

My collection of Docker and GitHub Actions templates.

 Templates

 Docker
- `Dockerfile.python` - Python Flask app
- `Dockerfile.nginx` - Static HTML website
- `docker-compose.yml` - Multi-container setup

 GitHub Actions
- `docker-build.yml` - Build and push to Docker Hub
- `simple-ci.yml` - Basic CI workflow
- `structure.yml` - Workflow structure reference

	How to Use

```bash
	Copy a template to your project
cp docker/Dockerfile.python ../my-project/Dockerfile
cp github-actions/docker-build.yml ../my-project/.github/workflows/ci.yml
