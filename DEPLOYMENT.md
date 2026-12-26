# Deployment

Every push to `main` runs `.github/workflows/ci-cd.yml`:

1. **Build and test**: `npm ci` and `npm run build`. Pull requests stop here.
2. **Build and push image**: builds the Docker image and pushes it to
   `ghcr.io/usmankayani714/wikidata-explorer` tagged `latest` and with the commit SHA.
3. **Deploy to AWS**: copies `docker-compose.prod.yml` to the server over SSH, pulls the
   new image and restarts the container. The app is served on port 80.

## One-time server setup (EC2)

1. In the instance's security group, allow inbound TCP **22** (SSH) and **80** (HTTP).
2. SSH in and install Docker with the Compose plugin.

   Ubuntu:

   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   ```

   Amazon Linux 2023:

   ```bash
   sudo dnf install -y docker
   sudo systemctl enable --now docker
   sudo usermod -aG docker $USER
   sudo mkdir -p /usr/local/lib/docker/cli-plugins
   sudo curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-$(uname -m) \
     -o /usr/local/lib/docker/cli-plugins/docker-compose
   sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
   ```

3. Log out and back in, then check with `docker compose version`.

The image is built for `linux/amd64`. For an ARM (Graviton) instance, change
`platforms` in the workflow to `linux/arm64`.

## GitHub secrets

Add these under **Settings → Secrets and variables → Actions**:

| Secret         | Value                                                      |
| -------------- | ---------------------------------------------------------- |
| `AWS_HOST`     | Public IP or DNS name of the instance                      |
| `AWS_USER`     | SSH user (`ubuntu` on Ubuntu, `ec2-user` on Amazon Linux)  |
| `AWS_SSH_KEY`  | Full contents of the private key (`.pem`) for that user    |
| `AWS_SSH_PORT` | Optional, defaults to 22                                   |

Or with the GitHub CLI:

```bash
gh secret set AWS_HOST --body "1.2.3.4"
gh secret set AWS_USER --body "ubuntu"
gh secret set AWS_SSH_KEY < ~/path/to/key.pem
```

The deploy job uses the `production` environment, which GitHub creates on first run.
You can add required reviewers to it under **Settings → Environments** to approve
each deploy by hand.
