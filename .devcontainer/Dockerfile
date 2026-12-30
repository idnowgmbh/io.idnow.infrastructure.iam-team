FROM mcr.microsoft.com/devcontainers/base:noble

# -----------------------------------------------------------------------------
# Base packages
#
# `apt-get update` must live in the same layer as the install. BuildKit caches
# the update layer independently, so a cached index against a mirror that has
# since moved produces 404s for superseded package versions - that is what
# broke the python3.12 and curl downloads in an earlier build.
# -----------------------------------------------------------------------------
RUN apt-get update && apt-get install -y --fix-missing \
      apt-transport-https ca-certificates curl gnupg unzip wget lsb-release \
      software-properties-common git-credential-oauth \
      python3 python3-pip python3-venv \
      iputils-ping dnsutils \
      libglib2.0-bin libnss3 libdbus-1-3 \
      libatk1.0-dev libatk-bridge2.0-dev \
      libcups2-dev libxkbcommon-dev libxcomposite-dev \
      xserver-xorg libpango-1.0-0 libasound2-dev \
 && rm -rf /var/lib/apt/lists/*

# -----------------------------------------------------------------------------
# Python 3.13
#
# Every Lambda Pipfile pins python_version = "3.13" and the Amplify build
# installs 3.13 via pyenv. Ubuntu noble only ships 3.12, so pipenv cannot
# resolve the interpreters here without this, which makes Lambda dependency
# problems unreproducible locally.
#
# The system `python3` intentionally stays on 3.12 so apt and distro tooling
# keep working; pipenv finds 3.13 by name.
# -----------------------------------------------------------------------------
RUN add-apt-repository -y ppa:deadsnakes/ppa \
 && apt-get update \
 && apt-get install -y --no-install-recommends python3.13 python3.13-venv python3.13-dev \
 && python3.13 --version \
 && rm -rf /var/lib/apt/lists/*

# Git configuration.
# safe.directory must name this repository. The previous value pointed at
# io.idnow.infrastructure.common, a different repo, so it never suppressed the
# dubious-ownership error it was added for.
RUN printf '%s\n' \
      '[safe]' \
      '    directory = /workspaces/io.idnow.infrastructure.iam-team' \
      '' \
      '[credential "https://gitlab.eu.idnow.group"]' \
      '    helper = cache --timeout 21600' \
      '    helper = oauth' \
      '    oauthClientId = 291489010cb303bdfbd5c4929f6225be95ed38fde423c0282967fb9a43c680a5' \
      '    oauthScopes = read_repository write_repository' \
      '    oauthAuthURL = /oauth/authorize' \
      '    oauthTokenURL = /oauth/token' \
      '    oauthDeviceAuthURL = /oauth/authorize_device' \
    > /etc/gitconfig

# -----------------------------------------------------------------------------
# OpenTofu (signed apt repo)
# -----------------------------------------------------------------------------
RUN install -m 0755 -d /etc/apt/keyrings \
 && curl -fsSL https://get.opentofu.org/opentofu.gpg -o /etc/apt/keyrings/opentofu.gpg \
 && curl -fsSL https://packages.opentofu.org/opentofu/tofu/gpgkey \
      | gpg --batch --yes --no-tty --dearmor -o /etc/apt/keyrings/opentofu-repo.gpg \
 && chmod a+r /etc/apt/keyrings/opentofu.gpg /etc/apt/keyrings/opentofu-repo.gpg \
 && printf '%s\n' \
      'deb [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main' \
      'deb-src [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main' \
    > /etc/apt/sources.list.d/opentofu.list \
 && chmod a+r /etc/apt/sources.list.d/opentofu.list \
 && apt-get update \
 && apt-get install -y tofu \
 && rm -rf /var/lib/apt/lists/*

# -----------------------------------------------------------------------------
# Terramate
#
# Installed from the signed release asset with a checksum check, instead of the
# project's apt repository. That repository publishes neither InRelease nor a
# key, so the previous configuration used `deb [trusted=yes]`, which disables
# signature verification entirely: anyone able to control that host could
# inject a package installed as root.
# -----------------------------------------------------------------------------
ARG TERRAMATE_VERSION=0.17.4
RUN ARCH="$(dpkg --print-architecture)" \
 && cd /tmp \
 && TERRAMATE_DEB="terramate_${TERRAMATE_VERSION}_linux_${ARCH}.deb" \
 && curl -fsSL -o "$TERRAMATE_DEB" \
      "https://github.com/terramate-io/terramate/releases/download/v${TERRAMATE_VERSION}/${TERRAMATE_DEB}" \
 && curl -fsSL -o terramate-checksums.txt \
      "https://github.com/terramate-io/terramate/releases/download/v${TERRAMATE_VERSION}/checksums.txt" \
 && grep -F " ${TERRAMATE_DEB}" terramate-checksums.txt | sha256sum -c - \
 && dpkg -i "$TERRAMATE_DEB" \
 && rm -f "$TERRAMATE_DEB" terramate-checksums.txt \
 && command -v terramate

# -----------------------------------------------------------------------------
# Terraform and Packer (signed HashiCorp repo)
# -----------------------------------------------------------------------------
RUN curl -fsSL https://apt.releases.hashicorp.com/gpg \
      | gpg --batch --yes --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg \
 && chmod a+r /usr/share/keyrings/hashicorp-archive-keyring.gpg \
 && printf '%s\n' \
      "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
    > /etc/apt/sources.list.d/hashicorp.list \
 && apt-get update \
 && apt-get install -y terraform packer \
 && rm -rf /var/lib/apt/lists/*

# -----------------------------------------------------------------------------
# Python packages for the Lambda tooling, on the system interpreter (3.12)
#
# `packaging` first, with --ignore-installed. The distro ships packaging 24.0
# with no RECORD file, so pip refuses to uninstall it, and pipx requires
# >=26. Installing our own copy into /usr/local (which shadows the distro
# copy) without uninstalling theirs satisfies pipx without touching apt.
# -----------------------------------------------------------------------------
RUN python3 -m pip install --break-system-packages --ignore-installed "packaging>=26" \
 && python3 -m pip install --break-system-packages pipx boto3 sslib pillow qrcode pyotp cryptography \
 && python3 -m pip install --break-system-packages "pipenv==2026.7.1"

RUN python3 -m pipx ensurepath \
 && python3 -m pipx install --global aws-sso-util

# -----------------------------------------------------------------------------
# AWS CLI v2
# -----------------------------------------------------------------------------
RUN ARCH="$(dpkg --print-architecture)" \
 && case "$ARCH" in \
      arm64) AWS_ARCH=aarch64 ;; \
      amd64) AWS_ARCH=x86_64 ;; \
      *) echo "unsupported architecture: $ARCH" >&2; exit 1 ;; \
    esac \
 && curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-${AWS_ARCH}.zip" -o /tmp/awscliv2.zip \
 && unzip -q /tmp/awscliv2.zip -d /tmp \
 && /tmp/aws/install \
 && rm -rf /tmp/aws /tmp/awscliv2.zip \
 && aws --version

# -----------------------------------------------------------------------------
# AWS Session Manager plugin
# -----------------------------------------------------------------------------
RUN ARCH="$(dpkg --print-architecture)" \
 && case "$ARCH" in \
      arm64) SMP_ARCH=ubuntu_arm64 ;; \
      amd64) SMP_ARCH=ubuntu_64bit ;; \
      *) echo "unsupported architecture: $ARCH" >&2; exit 1 ;; \
    esac \
 && curl -fsSL \
      "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/${SMP_ARCH}/session-manager-plugin.deb" \
      -o /tmp/session-manager-plugin.deb \
 && dpkg -i /tmp/session-manager-plugin.deb \
 && rm -f /tmp/session-manager-plugin.deb

# -----------------------------------------------------------------------------
# Terraformer
#
# Pinned instead of resolving "latest" from the GitHub API at build time, so
# the same Dockerfile produces the same binary. The project publishes no
# checksum asset, so the download itself is not integrity-verified.
# -----------------------------------------------------------------------------
ARG TERRAFORMER_VERSION=0.8.30
RUN ARCH="$(dpkg --print-architecture)" \
 && curl -fsSL -o "/tmp/terraformer-aws-linux-${ARCH}" \
      "https://github.com/GoogleCloudPlatform/terraformer/releases/download/${TERRAFORMER_VERSION}/terraformer-aws-linux-${ARCH}" \
 && chmod +x "/tmp/terraformer-aws-linux-${ARCH}" \
 && mv "/tmp/terraformer-aws-linux-${ARCH}" /usr/local/bin/terraformer \
 && command -v terraformer

# -----------------------------------------------------------------------------
# Node 22.17
#
# Matches the version Amplify builds with (see amplify.yml and
# deployment/template.yml). The devcontainer previously installed Node 24, so
# the app was exercised on a different runtime than the one that deploys it.
#
# nvm resolves "22.17" to the newest 22.17.x, so the installed directory is
# discovered rather than hardcoded.
# -----------------------------------------------------------------------------
ENV NVM_DIR=/usr/local/nvm

RUN mkdir -p "$NVM_DIR" \
 && curl -fsSL -o /tmp/nvm-install.sh https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh \
 && bash /tmp/nvm-install.sh \
 && rm -f /tmp/nvm-install.sh \
 && bash -c 'source "$NVM_DIR/nvm.sh" \
      && nvm install 22.17 \
      && nvm alias default 22.17 \
      && NODE_BIN="$(dirname "$(nvm which 22.17)")" \
      && ln -sf "$NODE_BIN/node" /usr/local/bin/node \
      && ln -sf "$NODE_BIN/npm"  /usr/local/bin/npm \
      && ln -sf "$NODE_BIN/npx"  /usr/local/bin/npx' \
 && node --version \
 && npm --version

# Amplify CLI, at the version the Amplify build installs. Having it locally
# makes `amplify api gql-compile` available, which is the check that catches
# schema transformer errors before a deploy.
RUN npm install -g @aws-amplify/cli@14.0.0 @anthropic-ai/claude-code \
 && NODE_PREFIX="$(npm prefix -g)" \
 && ln -sf "$NODE_PREFIX/bin/amplify" /usr/local/bin/amplify \
 && if [ -e "$NODE_PREFIX/bin/claude" ]; then ln -sf "$NODE_PREFIX/bin/claude" /usr/local/bin/claude; fi \
 && npm cache clean --force \
 && amplify --version

# Load NVM in interactive shells for every user.
RUN printf '%s\n' \
      'export NVM_DIR=/usr/local/nvm' \
      '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"' \
    > /etc/profile.d/nvm.sh
