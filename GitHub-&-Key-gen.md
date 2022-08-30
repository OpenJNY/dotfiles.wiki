[Welcome to the dotfiles wiki!](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

```bash
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
&& sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
&& sudo apt update \
&& sudo apt install gh -y
```

```bash
gh auth login
```

```
cat <<EOF > ~/.ssh/config
Host github.com
    HostName github.com
    IdentityFile $HOME/.ssh/id_ed25519
    User git
EOF

ssh -T github.com
```