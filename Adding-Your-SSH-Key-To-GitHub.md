# Adding Your SSH Key to GitHub

## Prerequisites
* GitHub account

### Step 0: Check for Existing Key Pair
1. You may already have an existing key pair for your linux user account. Check for the existence of a suitable pair by executing the following command in a terminal:
```
ls -al ~/.ssh
```
The directory may contain a few files, but if a key pair already exists there will be two files named in the form of e.g. 'id_rsa' and 'id_rsa.pub'. _If these two files are present you may skip Step 1, otherwise proceed to create a new key pair._ 

__Take care to not overwrite any existing key pair by generating a new one if they are already present on your system, as you would risk interfering with your SSH access to any hosts you may have had previously set up.__

### Step 1: Create A New Key Pair
Meanwhile, back in your terminal, execute the following command to begin the key generation process:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
The first prompt will ask for a location to save the files, press ENTER to accept the default. The next prompts will ask for a passphrase, enter a password you would like to protect the key with. Pressing ENTER will successfully complete the key generation process. 

The two newly-generated files together comprise a key pair. One file is the private part, while the file named ending in .pub is the public part of the key. The public part can be publicly shared and is kept on your local host. The private part is kept secret and only a copy is given to a remote system when it requires to subsequently validate the identity of connections between the two hosts by comparing the public part you send it against its copy of your private key. Once properly set up, this functionality can also be leveraged to enable password-less or non-interactive login sessions between the two hosts.

### Step 2: Copy Key Contents to Clipboard Buffer
In your terminal, execute the following command:
```

```

### Step 3: Add Key Contents to GitHub User Account Settings

### Step 4: Test SSH Access and Register Remote Host Fingerprint
Execute the following command:
```
```