# Dotfiles

## Description

Opinionated dotfiles for \*nix based personal and work development environments,
managed by [Chezmoi](https://www.chezmoi.io).

## Setup

Before running the installation, you need to configure environment variables with your credentials.

**Requirements:**

1. Ubuntu (VM, Baremetal or WSL) or MacOS target operating system
2. curl installed in target operating system
3. A text editor (vi, nano, etc.)

**Steps:**

1. **Download the environment template**:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/arrrgi/dotfiles/main/.env.example -o .env && chmod 0600 .env
   ```

2. **Edit the `.env` file with your credentials:**

   ```bash
   vi .env
   ```

   Replace the placeholder values with your actual credentials. See the file comments for which variables are required for your target environment:

   - **MacOS**: GIT_NAME, GIT_EMAIL, GIT_GH_USERNAME, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION
   - **WSL**: GIT_NAME, GIT_EMAIL, GIT_ADO_USERNAME, GIT_ADO_ORG, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION
   - **Ubuntu Home Lab**: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION
   - **Work/VPS/Media Servers**: No variables required

> NOTE: Do not check in the `.env` file or store it in a shared location. Loading credentials only for the install and unsetting them immediately helps prevent secrets from leaking into long-lived shell sessions.

1. **Load the values temporarily and run the installation**:

   ```bash
   set -o allexport && \
   source .env && \
   sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply arrrgi --use-builtin-git=true && \
   rm -f .env && \
   exec zsh
   ```

> NOTE: You can pass the `--branch=ref` parameter as an option if you wish to apply a config that is from an alternative branch.

## License

MIT
