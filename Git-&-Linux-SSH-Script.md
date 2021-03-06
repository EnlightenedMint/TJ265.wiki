### Git commands:
`git clone [URL]` copy a repo from URL

`git add .` updates the index using the current content found in the working tree, to prepare the content staged for the next commit.

`git status` Show the working tree status

`git commit -m "words words"` Record changes to the repo with a message

`git push` Push changes to repo

`git checkout .` Ignore/revert changes to tree

`git pull` Fetch from and integrate with another repository or a local branch


***
### Hardening SSH:
[Create an RSA Keypair with no passphrase is required.  Copy the PUBLIC key to the local repo, see the last two lines.](https://imgur.com/a/AyobdjZ)

Creating a user that signs in without pass using RSA priv key:

1. `sudo useradd -m -d /home/sys265 -s /bin/bash sys265`: -m = create a home directory : -d The new user will be created using HOME_DIR as the value for the user's login directory : -s name of the user's login shell

2. `sudo mkdir /home/sys265/.ssh`: make a directory

3. `sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys`: Copy file to directory

4. `sudo chmod 700 /home/sys265/.ssh`: set perms

5. `sudo chmod 600 /home/sys265/.ssh/authorized_keys`: set perms

6. `sudo chown -R sys265:sys265 /home/sys265/.ssh`: change file owner and group : -R = operate on fil and dir recursively 