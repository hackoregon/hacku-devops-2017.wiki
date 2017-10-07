# Adding Your SSH Key to GitHub
In which a key pair is generated and added to your GitHub user account to allow SSH and git access.

## Prerequisites
* GitHub account

### Step 0: Check for Existing Key Pair
You may already have an existing key pair for your linux user account. Check for the existence of a suitable pair by executing the following command in a terminal:
```
$ ls -al ~/.ssh
```
The directory may contain a few files, but if a key pair already exists there will be two files named in the form of e.g. 'id_rsa' and 'id_rsa.pub'. _If these two files are present you may skip Step 1, otherwise proceed to create a new key pair._ 

__Take care to not overwrite any previously-existing key pair by generating a new one if they are already present on your system, as you would risk interfering with your SSH access to any hosts you may have had previously set up.__

### Step 1: Create A New Key Pair
Meanwhile, back in your terminal, execute the following command to begin the key generation process:
```
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
The first prompt will ask for a location to save the files, press ENTER to accept the default. The next prompts will ask for a passphrase, enter a password you would like to protect the key with. Pressing ENTER will successfully complete the key generation process. List the contents of the ~/.ssh directory and you should see two new files, 'id_rsa' and 'id_rsa.pub'.

> The two newly-generated files together comprise a key pair. One file is the private part, while the file named ending in .pub is the public part of the key. The public part can be publicly shared and is kept on your local host. The private part is kept secret and only a copy is given to a remote system when it requires to subsequently validate the identity of connections between the two hosts by comparing the public part you send it against its copy of your private key. Once properly set up, this functionality can also be leveraged to enable password-less or non-interactive login sessions between the two hosts.

Execute the following command to ensure that the ssh-agent is running on your system:
```
$ eval "$(ssh-agent -s)"
```
You should see a short status message displaying the ssh-agent's pid:
```
$ eval "$(ssh-agent -s)"
Agent pid 59566
```
Execute the following command to add your private key file to the ssh-agent's keyring:
```
$ ssh-add ~/.ssh/id_rsa
```

Your local system is now set up to gain access to other hosts that have your private key and can use it to validate your public key part.

### Step 2: Copy Key Contents to Clipboard Buffer
In your terminal, execute the following commands to install xclip and use it to copy the contents of your public key file to the clipboard's buffer:
```
$ sudo apt-get install xclip
$ xclip -sel clip < ~/.ssh/id_rsa.pub
```
> If xclip is not available on your system, you can open the file '~/.ssh/id_rsa.pub' in a text editor or use the cat command in a terminal to view or copy its contents.

### Step 3: Add Key Contents to GitHub User Account Settings
In a browser, navigate to [https://github.com](https://github.com) and open your user account's Settings. Under SSH and GPG Keys, click Add SSH Key, enter a title, and paste the public key contents from your clipboard into the Key field. Click Add SSH Key to complete adding the key to your account.

Your GitHub account is now set up properly to accept SSH connections from any host that can furnish the private part of your key and its passphrase.

> A GPG key can also be added to your account, but it would serve a different purpose- to verify your identity when making commits to a repo.

### Step 4: Test SSH Access and Register Remote Host Fingerprint
Back in your terminal, execute the following command to open a SSH connection to GitHub using your git user:
```
$ ssh git@github.com
```
When prompted to save the remote host's fingerprint in the SSH system's known_hosts, press ENTER to do so. You will see a message from GitHub regarding successful authentication but SSH access not being allowed and the connection will be closed.
```
$ ssh git@github.com
PTY allocation request failed on channel 0
Hi nam20485! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
```
This is expected and means that you have successfully set up publickey authentication between your local system user account and GitHub. 

_*Content condensed from: [https://help.github.com/articles/connecting-to-github-with-ssh/](https://help.github.com/articles/connecting-to-github-with-ssh/)_