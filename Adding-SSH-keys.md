# Steps to generate SSH keys and add it in servers.

#### NOTE: These steps are based on Linux systems. Refer to OpenSSH or PuTTY for equivalent steps

## Table of Contents
1. [Step 1: Generating SSH keys](#step-1-generating-ssh-keys)
2. [Step 2: Add key to server](#step-2-add-key-to-server)
3. [FAQ](#faq)
4. [Helpful Resources](#helpful-resources)

## Step 1: Generating SSH keys
Run `ssh-keygen -t <algorithm> -C <email>`
  - Example: `ssh-keygen -t rsa -C example@gmail.com`
  - By default, it uses `rsa` algorithm, which is the recommended strategy.
  - If you use `ed25519` or latest keys, there might be chances that you need to enter password everytime. So stick with `rsa`.

File name:
  - Use the default file name (like `id_ed25519`) if you want only one key in your machine.
  - However, it is not the practical way if you use two or more SSH keys, which is usually the case.
  - If so, then follow the steps (after creating the key):
    - Run `eval $(ssh-agent -s)`
    - Run `ssh-add <path/to/private/key>`
      - Example: `ssh-add ~/.ssh/example_key` where `example_key` is the file name of the key you created.

***


## Step 2: Add key to server
### Non-GitHub
Follow these steps:
  - Run `ssh-copy-id -i <path/to/private/key> <user>@<hostname or ip>`
    - Example `ssh-copy-id -i ~/.ssh/example_key root@127.0.0.1` where `example_key` is the file name of the key you created.
    - This step copies your public key and adds it to `~/.ssh/authorized_keys` file in your server.
  - It may or may not ask for password. Do whatever it asks.
  - Now you can SSH into the server without using password! `ssh <user>@<hostname or ip>`

### GitHub
Follow these steps:
  - Adding public key in GitHub
    - Copy the contents of `<path/to/key>.pub`. (i.e. Copy the public key)
      - Example: Run `cat ~/.ssh/example_key.pub` where `example_key.pub` is the file name of the key you generated.
      - Copy the contents of the file as displayed in the terminal.
    - Go to [this page in GitHub](https://github.com/settings/keys) and add your SSH key.
  - Check connection
    - Run `ssh -vT git@github.com` in your terminal
    - Type yes
    - And that's all

***

## FAQ
### When I try `ssh git@github.com` or `ssh <user>@<hostname or ip>`, I get permission denied(publickey) :(
- This error occurs when the `ssh-agent` cannot access the private key because it does not use the default name (like id_rsa or id_e25519). So try to fix it by following these steps:
  - Run `eval $(ssh-agent -s)`. It is sort of restarting the ssh-agent.
  - Run `ssh-agent </path/to/private/key>`.
    - Example: `ssh-agent ~/.ssh/example_key` where `example_key` is the key you generated in first step.
  - Now try to connect to the server: `ssh git@github.com` or `ssh <user>@<hostname or ip>`

### How to find what error is actually causing when trying to connect?
- Use the option `-v` to display verbose.
- Usually this is the easiest way to debug the issue.
- Example: `ssh -vT git@github.com`

### How to check if something is wrong with file permissions?
Read this [IBM post](https://www.ibm.com/support/pages/configuring-ssh-login-without-password) and hope you may find your answer.


***

## Helpful Resources
1. [Server keeps asking for password after I've copied my SSH Public Key to authorized_keys](https://askubuntu.com/questions/110814/server-keeps-asking-for-password-after-ive-copied-my-ssh-public-key-to-authoriz)
2. [Git: How to solve Permission denied (publickey) error when using Git?](https://stackoverflow.com/questions/2643502/git-how-to-solve-permission-denied-publickey-error-when-using-git)
3. [IBM post](https://www.ibm.com/support/pages/configuring-ssh-login-without-password)
