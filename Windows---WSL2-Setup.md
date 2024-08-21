## Setup GitHub Signed Commits

1. Install Git for Windows
2. Install GPG4Win
    - import / create key pair
    - configure git
        - `git config --global user.name <username>`
        - `git config --global user.email <email>`
        - `git config --global user.signingkey <key-id>`
        - `git config --global commit.gpgsign true`
    - inform GitHub of the key

## Configure WSL
- %USERDIR%/.wslconfig
- /etc/wsl.conf
- /etc/fstab

## Disable SUDO password
- `sudo echo "$USER ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USER`
- `sudo chmod 0644 /etc/sudoers.d/$USER`

## Configure SSH for GitHub
- Transfer key(s)
- create ~/.ssh/config
