# .bashrc

Your bash environment is configured via the file `~/.bashrc` (or sometimes `~/.bash_profile`).

> On NAF machines the default is a zsh shell. If you want to change to bash by default, add `exec bash` to `~/.zprofile`

If these files to not exist, you can just create them. It is recommended to make use of shared configurations in [artus-analysis/bashrc](https://github.com/artus-analysis/bashrc).

# SSH Keys

You can generate your own key for SSH authentification using one of the two commands
```bash
ssh-keygen -t rsa
ssh-keygen -t dsa
```
This has to be done only once. Then the public key is then installed on any the remote machine with the corresponding command
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<address of remote machine>
ssh-copy-id -i ~/.ssh/id_dsa.pub <user>@<address of remote machine>
```
in order to simplify the authentification at this machine. A passwort is then only needed to unlock the key.