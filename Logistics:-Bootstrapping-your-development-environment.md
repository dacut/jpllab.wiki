## What machines to use
You may use your Mac or Linux laptop, or the lab cluster. **Windows is not supported for parts of this lab.**

### Setting up a Mac laptop
1. Install Homebrew, if you have not already done so: https://brew.sh/
2. Install Python 3: `brew install python3`
3. Install virtualenv: `pip3 install virtualenv`
4. Optional: Install Jupyter Notebooks: `pip3 install jupyter`
5. Download the AWS access and secret key using the directions below.

### Setting up an Ubuntu 16.04 LTS laptop
1. Update your APT repository information: `sudo apt-get update`
2. Install Python 3, pip, and virtualenv: `sudo apt-get -y install python3 python3-pip python3-virtualenv`
3. Optional: Install Jupyter Notebooks: `sudo pip3 install jupyter`
4. Download the AWS access and secret key using the directions below.

### Accessing the lab cluster from a Windows laptop
1. Install PuTTY if you don't already have it. Choose either the [64-bit installer](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.69-installer.msi) or [32-bit installer](https://the.earth.li/~sgtatham/putty/latest/w32/putty-0.69-installer.msi).
2. Download the PuTTY PPK file using the directions below.
3. In the PuTTY configuration window (see below for details):
  * Set the autologin username (Connection > Data, Auto-login username) to your lab username
  * Add the PPK file to PuTTY (Connection > SSH > Auth, Private key file for authentication)
  * Set the hostname (Session, Host Name) to `cluster.jpllab.net`, set the session name to `cluster.jpllab.net`, and click on Save
  * In the future, you can log in by double-clicking on the `cluster.jpllab.net` session.

![PuTTY Autologin Username](http://jpllab.net/putty-autologin-username.png) ![PuTTY PPK Key](http://jpllab.net/putty-private-key.png) ![PuTTY Save Session](http://jpllab.net/putty-session-save.png)


## Credentials
You should have a lab credentials card with your lab username and a password:  
![](http://jpllab.net/credential-label-sample.png)

### AWS credentials
You will need AWS credentials to make AWS API calls. The lab machines are already configured for you. If you wish to use your own laptop, you can get the access and secret key at https://keys.jpllab.net.

### SSH credentials
Accessing the lab cluster will require an SSH key. Download the SSH key at https://keys.jpllab.net. You will need your username and password to decrypt the keys.

## Lab cluster

For MacOS and Linux, you will need to `chmod 600 labkey.pem` first.  
To log into a lab machine: <code>ssh -i labkey.pem lab<i>nnn</i>@cluster.jpllab.net</code>

For 

## Editing files
Use the text editor of your choice to edit code. The lab servers have emacs, nano, and vi configured.

If you prefer, you may use a Jupyter Notebook. To launch it from your laptop, type: `