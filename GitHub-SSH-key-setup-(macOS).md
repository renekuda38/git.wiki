This guide is mainly for my personal usage. 
But feel free to use it.

**Check the [official guides](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys).**
***

### 1. Check existing SSH keys in your home directory
- `ls -al ~/.ssh`
### 2. Generate SSH keys
- `ssh-keygen -t ed25519 -C "your_email@example.com"`
- if you are using a legacy system that doesn't support the Ed25519 algorithm, use:

  `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

### 3. Add SSH key to the ssh-agent
**3.1 Start ssh-agent in the background**
- `eval "$(ssh-agent -s)"`
