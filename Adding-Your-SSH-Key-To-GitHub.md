# Adding Your SSH Key to GitHub

## Prerequisites
* GitHub account

### Step 0: Check for Existing Key Pair
You may already have an existing key pair for your linux user account. Check for the existence of a suitable pair by executing the following command in a terminal:
```
ls -al ~/.ssh
```
The directory may contain a few files, but if a key pair already exists there will be two files named in the form of e.g. 'id_rsa' and 'id_rsa.pub'. _If these two files are present you may skip Step 1, otherwise proceed to create a new key pair._ 

__Take care to not overwrite any previously-existing key pair by generating a new one if they are already present on your system, as you would risk interfering with your SSH access to any hosts you may have had previously set up.__

### Step 1: Create A New Key Pair
Meanwhile, back in your terminal, execute the following command to begin the key generation process:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
The first prompt will ask for a location to save the files, press ENTER to accept the default. The next prompts will ask for a passphrase, enter a password you would like to protect the key with. Pressing ENTER will successfully complete the key generation process. List the contents of the ~/.ssh directory and you should see two new files, 'id_rsa' and 'id_rsa.pub'.

> The two newly-generated files together comprise a key pair. One file is the private part, while the file named ending in .pub is the public part of the key. The public part can be publicly shared and is kept on your local host. The private part is kept secret and only a copy is given to a remote system when it requires to subsequently validate the identity of connections between the two hosts by comparing the public part you send it against its copy of your private key. Once properly set up, this functionality can also be leveraged to enable password-less or non-interactive login sessions between the two hosts.

Execute the following command to ensure that the ssh-agent is running on your system:
```
eval "$(ssh-agent -s)"
```
You should see a short status message displaying the ssh-agent's pid:
```
Agent pid 59566
```
Execute the following command to add your private key file to the ssh-agent's keyring:
```
ssh-add ~/.ssh/id_rsa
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
In a browser, navigate to [https://github.com](https://github.com) and open your user's Account Settings. Under SSH & Access Keys, paste the contents of your clipboard into the field, identify the entry with a friendly display name, and click Add Entry.

Your GitHub account is now set up properly to accept SSH connections from any host that can furnish the private part of your key and its passphrase.

### Step 4: Test SSH Access and Register Remote Host Fingerprint
Back in your terminal, execute the following command to use SSH to attempt a connection to github using your git user:
```
```
You will 