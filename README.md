# dotfiles

## Prerequisites

- curl
- git
- gpg
- shasum or sha256sum

## Bootstrap with mise

- https://mise.jdx.dev/installing-mise.html
- https://mise.en.dev/bootstrap.html

```sh
set -eu
mise_version=2026.12.7
mise_key=24853EC9F655CE80B48E6C3A8B81C9D17413A06D
mise_tmp=$(mktemp -d)

# Download the signed installer and release key.
gpg --homedir "$mise_tmp" --batch --keyserver hkps://keys.openpgp.org --recv-keys "$mise_key"
curl -fsSL -o "$mise_tmp/install.sh.sig" "https://github.com/jdx/mise/releases/download/v${mise_version}/install.sh.sig"

# Verify the signature and extract the installer.
gpg --homedir "$mise_tmp" --batch --output "$mise_tmp/install.sh" --decrypt "$mise_tmp/install.sh.sig"

# Install mise.
MISE_VERSION="v${mise_version}" sh "$mise_tmp/install.sh"
rm -rf "$mise_tmp"

# Clone the dotfiles.
git clone git@github.com:3w36zj6/dotfiles.git
cd dotfiles

# Apply the configuration.
MISE_GLOBAL_CONFIG_FILE=".config/mise/config.toml" "$HOME/.local/bin/mise" bootstrap --force-dotfiles

# Restart shell
```

## Post-bootstrap configuration

### Local environment variables

Local environment variables are managed separately in `.envs.local.sh`:

```sh
cat > ~/.envs.local.sh << 'EOF'
export YOUR_VARIABLE="your-value"
EOF
```

### Local Git configuration

Local git configuration is managed separately in `.gitconfig.local`:

```sh
cat > ~/.gitconfig.local << 'EOF'
[user]
	email = your-email@example.com
	name = your-name
EOF
```
