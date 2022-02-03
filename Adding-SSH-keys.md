## Steps to generate SSH keys and add it in servers.

1. `ssh-keygen -t <algorithm> -C <email>`
  - By default, it uses `rsa` algorithm, which is the recommended strategy.
  - If you use `ed25519 or latest keys, there might be chances that you need to enter password everytime. So stick with `rsa`.
