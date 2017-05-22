# Logging into the AWS console
To log into the AWS console, use the credentials provided on the lab card and browse to https://scilab.signin.aws.amazon.com/console

# What machines to use
You may use your Mac or Linux laptop, or access the lab cluster from Mac, Linux, or Windows. **Parts of this lab will not run on Windows.**

## Setting up a Mac laptop
1. Install Homebrew, if you have not already done so: https://brew.sh/
2. Install Python 3: `brew install python3`
3. Install virtualenv, and the AWS CLI: `pip3 install virtualenv awscli`
4. Optional: Install Jupyter Notebooks: `pip3 install jupyter`
5. Get the AWS access and secret key from https://keys.jpllab.net/
6. Configure the AWS CLI with `aws configure`. Use `us-west-2` as the default region.

## Setting up an Ubuntu 16.04 LTS laptop
1. Update your APT repository information: `sudo apt-get update`
2. Install Python 3, pip, and virtualenv: `sudo apt-get -y install python3 python3-pip python3-virtualenv`
3. Install the AWS CLI: `pip3 install awscli`
4. Optional: Install Jupyter Notebooks: `sudo pip3 install jupyter`
5. Download the AWS access and secret key using the directions from "AWS credentials" below.
6. Get the AWS access and secret key from https://keys.jpllab.net/
7. Configure the AWS CLI with `aws configure`. Use `us-west-2` as the default region.

## Setting up your account on the lab cluster.
1. Follow the directions below for accessing the cluster; there are separate directions for MacOS/Linux and Windows.
2. Get the AWS access and secret key from https://keys.jpllab.net/
3. Configure the AWS CLI with `aws configure`. Use `us-west-2` as the default region.

## Accessing the lab cluster from a Mac or Linux laptop
1. Download the PEM file from https://keys.jpllab.net/
2. Reset the permissions on this file: `chmod 600 ~/Downloads/labkey.pem`
3. Log into the lab cluster: <code>ssh -i ~/Downloads/labkey.pem lab<i>nnn</i>@cluster.jpllab.net</code>
    * You may also log into individual machines, cluster-1.jpllab.net through cluster-3.jpllab.net.

## Accessing the lab cluster from a Windows laptop
1. Install PuTTY if you don't already have it. Choose either the [64-bit installer](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.69-installer.msi) or [32-bit installer](https://the.earth.li/~sgtatham/putty/latest/w32/putty-0.69-installer.msi).
2. Download the PuTTY PPK file using the directions from https://keys.jpllab.net/
3. In the PuTTY configuration window (see below for details):
    * Set the autologin username (Connection > Data, Auto-login username) to your lab username
    * Add the PPK file to PuTTY (Connection > SSH > Auth, Private key file for authentication)
    * Set the hostname (Session, Host Name) to `cluster.jpllab.net`, set the session name to `cluster.jpllab.net`, and click on Save
    * You may also log into individual machines, cluster-1.jpllab.net through cluster-3.jpllab.net.
    * In the future, you can log in by double-clicking on the `cluster.jpllab.net` session.

![PuTTY Autologin Username](http://jpllab.net/putty-autologin-username.png) ![PuTTY PPK Key](http://jpllab.net/putty-private-key.png) ![PuTTY Save Session](http://jpllab.net/putty-session-save.png)