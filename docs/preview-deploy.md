# Preview deploys on your own AWS instance

This guide sets up a public preview deployment for Gumroad on a single EC2 instance. The target outcome is a reusable URL you can include in PRs, along with QA steps and a before/after video.

## Why this setup

Gumroad is not a single-process Rails app. A usable preview environment needs MySQL, Redis, Mongo, Elasticsearch, MinIO, the Rails app, and usually Sidekiq. The local Docker stack already defines those dependencies, so the lowest-friction preview path is:

1. Run the backing services with Docker Compose.
2. Run Rails on the host in `development` with precompiled assets.
3. Put Nginx in front of it with HTTPS on a real domain.

This avoids production-only secrets, keeps Active Storage on MinIO, and still gives you a public URL reviewers can exercise.

## One-time AWS setup

Create an EC2 instance with:

- Ubuntu 22.04
- `t3.xlarge` or `t3a.xlarge`
- 80 GB or larger EBS volume
- security group ports `22`, `80`, and `443`

Create a DNS record pointing a host you control, such as `preview.example.com`, at the instance's public IP.

## Install system packages

```bash
sudo apt update
sudo apt install -y build-essential curl git nginx docker.io docker-compose-plugin libyaml-dev libssl-dev libreadline-dev zlib1g-dev libffi-dev libgmp-dev libjemalloc2 libvips ffmpeg imagemagick default-mysql-client
sudo usermod -aG docker "$USER"
```

Install the Ruby and Node versions required by [README.md](/Users/josephruocco/gumroad/README.md). `mise`, `asdf`, or `rbenv` all work as long as they match `.ruby-version` and `.node-version`.

## Clone and install the app

```bash
git clone git@github.com:YOUR_GITHUB_USER/gumroad.git
cd gumroad
bundle install
corepack enable
npm install
```

## Environment for preview mode

Create `.env.preview` with your public hostname:

```bash
RAILS_ENV=development
NODE_ENV=production
RAILS_SERVE_STATIC_FILES=1
PREVIEW_DEPLOYMENT=true
ACTION_CABLE_ADAPTER=async
CUSTOM_DOMAIN=preview.example.com
CUSTOM_ASSET_DOMAIN=preview.example.com
CUSTOM_API_DOMAIN=preview.example.com
CUSTOM_ANYCABLE_HOST=preview.example.com
LOCAL_PROXY_DOMAIN=https://preview.example.com
AWS_S3_ENDPOINT=http://127.0.0.1:9000
```

`PREVIEW_DEPLOYMENT=true` collapses the app, asset, API, and websocket hosts onto your preview domain so the app does not keep emitting Gumroad-owned domains.
`ACTION_CABLE_ADAPTER=async` keeps the first preview deploy simpler by avoiding a separate AnyCable process. If the feature you are testing depends on realtime updates, switch that back to `any_cable` and run the AnyCable processes separately.

## Start backing services

```bash
set -a
source .env.preview
set +a
LOCAL_DOCKER_COMPOSE_CONFIG=docker-compose-preview.yml LOCAL_DETACHED=true make local
```

This starts MySQL, Redis, Mongo, Elasticsearch, and MinIO from [docker/docker-compose-preview.yml](/Users/josephruocco/gumroad/docker/docker-compose-preview.yml). It intentionally does not start the local dev Nginx container, so host Nginx can own ports `80` and `443`.

## Seed the app and build assets

```bash
set -a
source .env.preview
set +a
bin/rails db:prepare
bin/rails assets:precompile
```

If you hit search-related errors on first boot, reindex from a Rails console:

```bash
bin/rails c
DevTools.delete_all_indices_and_reindex_all
```

## Run Rails and Sidekiq

Open two shells on the EC2 instance.

Shell 1:

```bash
cd ~/gumroad
set -a
source .env.preview
set +a
bin/rails server -b 127.0.0.1 -p 3000
```

Shell 2:

```bash
cd ~/gumroad
set -a
source .env.preview
set +a
RAILS_MAX_THREADS=5 USE_DB_WORKER_REPLICAS=true bundle exec sidekiq -q critical -q default -q low -q mongo
```

You can skip Sidekiq for some UI-only changes, but checkout, async jobs, and some admin flows will be incomplete without it.

## Put Nginx in front

Replace `preview.example.com` with your domain in `/etc/nginx/sites-available/gumroad-preview`:

```nginx
server {
  server_name preview.example.com;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 300;
  }
}
```

Enable it:

```bash
sudo ln -s /etc/nginx/sites-available/gumroad-preview /etc/nginx/sites-enabled/gumroad-preview
sudo nginx -t
sudo systemctl reload nginx
```

Then add TLS with Let's Encrypt:

```bash
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx -d preview.example.com
```

## Updating the preview for a branch

```bash
cd ~/gumroad
git fetch origin
git checkout your-branch
git pull
set -a
source .env.preview
set +a
bundle install
npm install
bin/rails db:prepare
bin/rails assets:precompile
sudo systemctl reload nginx
```

Restart the Rails and Sidekiq processes after the deploy if you are not running them under `systemd`, `tmux`, or `screen`.

The repo also includes helper scripts for the preview host:

```bash
bin/preview-infra up
bin/preview-infra ps
bin/preview-infra down
bin/preview-prepare
bin/preview-start
bin/preview-stop
bin/preview-update your-branch
```

`bin/preview-update` is the branch-backed flow. It assumes the EC2 checkout can `git fetch`, `git checkout`, and `git pull` the branch you want to preview.

## If you do not have a fork yet

You can still use the preview server today. The difference is that you update the EC2 checkout by copying changed files from your Mac instead of checking out your branch on the server.

Typical loop:

1. Make and test the change locally.
2. Copy the changed files to the server with `scp`.
3. SSH into the box and rerun the app prep commands.

Example:

```bash
scp -i ~/.ssh/gumroad-preview.pem app/javascript/components/Search.tsx ubuntu@YOUR_IP:~/gumroad/app/javascript/components/Search.tsx
scp -i ~/.ssh/gumroad-preview.pem app/views/layouts/application.html.erb ubuntu@YOUR_IP:~/gumroad/app/views/layouts/application.html.erb
```

Then on EC2:

```bash
cd ~/gumroad
bin/preview-prepare
sudo systemctl restart gumroad-rails
sudo systemctl restart gumroad-sidekiq
```

This is clunkier than a fork, but it works. Once you create a fork, `bin/preview-update your-branch` becomes the cleaner day-to-day flow.

## Keep Rails and Sidekiq alive with systemd

Create the Rails service:

```bash
sudo tee /etc/systemd/system/gumroad-rails.service >/dev/null <<'EOF'
[Unit]
Description=Gumroad Rails server
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/gumroad
EnvironmentFile=/home/ubuntu/gumroad/.env.preview
ExecStart=/bin/bash -lc 'source ~/.bashrc && bin/rails server -b 127.0.0.1 -p 3000'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Create the Sidekiq service:

```bash
sudo tee /etc/systemd/system/gumroad-sidekiq.service >/dev/null <<'EOF'
[Unit]
Description=Gumroad Sidekiq
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/gumroad
EnvironmentFile=/home/ubuntu/gumroad/.env.preview
ExecStart=/bin/bash -lc 'source ~/.bashrc && RAILS_MAX_THREADS=5 USE_DB_WORKER_REPLICAS=true bundle exec sidekiq -q critical -q default -q low -q mongo'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Load and enable them:

```bash
sudo systemctl daemon-reload
sudo systemctl enable gumroad-rails
sudo systemctl enable gumroad-sidekiq
sudo systemctl start gumroad-rails
sudo systemctl start gumroad-sidekiq
```

Check status and logs:

```bash
sudo systemctl status gumroad-rails
sudo systemctl status gumroad-sidekiq
journalctl -u gumroad-rails -f
journalctl -u gumroad-sidekiq -f
```

If you also want the Docker-backed services to come back under `systemd`, add one more unit:

```bash
sudo tee /etc/systemd/system/gumroad-preview-infra.service >/dev/null <<'EOF'
[Unit]
Description=Gumroad preview infrastructure
After=network-online.target docker.service
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/ubuntu/gumroad
ExecStart=/home/ubuntu/.docker/cli-plugins/docker-compose -f docker/docker-compose-preview.yml up -d
ExecStop=/home/ubuntu/.docker/cli-plugins/docker-compose -f docker/docker-compose-preview.yml down

[Install]
WantedBy=multi-user.target
EOF
```

Then load and enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable gumroad-preview-infra
sudo systemctl start gumroad-preview-infra
```

With all three services in place, the preview stack is much less tab-dependent and survives reboots cleanly.

## Shut it down cheaply

Stopping the EC2 instance stops compute charges. You still pay for the EBS volume and Elastic IP, but that is much cheaper than leaving the instance running.

Before stopping the instance:

```bash
cd ~/gumroad
bin/preview-infra down
sudo systemctl stop gumroad-rails
sudo systemctl stop gumroad-sidekiq
sudo systemctl stop nginx
```

Or use the helper:

```bash
cd ~/gumroad
bin/preview-stop
```

Then in AWS:

1. Go to `EC2 > Instances`
2. Select the preview instance
3. Click `Instance state`
4. Click `Stop instance`

Do not terminate the instance unless you want to destroy the environment.

## Bring it back later

1. Start the EC2 instance in AWS.
2. SSH in.
3. Start infrastructure and services:

```bash
cd ~/gumroad
bin/preview-start
```

4. Verify it:

```bash
curl -I https://preview.example.com
```

## What to send in a PR

Include:

1. The preview URL.
2. Exact QA steps with a test account if needed.
3. A short before/after video covering desktop and mobile.
4. The tests you added or updated.

For UI bug fixes, keep the QA steps concrete and tied to the invalid state you fixed. Reviewers should be able to open your preview link and prove the bug is gone in a minute or two.
