# Installing on Linux

> Packer is intended to be used on a local workstation and can be installed the same way regardless of distro
> Ubuntu 20.04 server, size small -- the size is due to the plugins
> Packer 1.5.6

1. Pull down compressed file
Navigate to packer.io > Downloads page
Right click and copy link of the version you want
Back in the terminal, use curl or wget to pull down the Packer zip file.

`curl https://release.hashicorp.com/packer/1.5.6/packer_1.5.6_linux_amd64.zip -o packer.zip`

2. Expand File
Use unzip to expand the file, providing us a single binary file called packer.

`unzip packer.zip`

3. Move binary
Move the binary to a location on the desired user's $PATH (or just /usr/bin/).

`sudo mv packer /usr/bin/`

4. Test the packer command

`packer --help`

5. Optional: Cleanup zip file

`rm packer.zip`

6. Build images
You can now get started building images!


# Installing on MacOS
> This is very similar to the Linux installation

1. Pull down compressed file
Navigate to packer.io > Downloads page
Instead of clicking the download button to directly install on system, R click and copy link
Back in the terminal, use curl or wget to pull down the Packer zip file.

`curl https://release.hashicorp.com/packer/1.5.6/packer_1.5.6_linux_amd64.zip -o packer.zip`

2. Expand File
Use unzip to expand the file, providing us a single binary file called packer.

`unzip packer.zip`

3. Move binary
Move the binary to a location on the desired user's $PATH (or just /usr/bin/).
From here, you can either move the binary to your path `echo $PATH` or, if you want it available to everyone, move it to /usr/local/bin

`sudo mv packer /usr/local/bin`

4. Test the packer command

`packer --help`

5. Optional: Cleanup zip file

`rm packer.zip`

6. Build images
You can now get started building images!


# Installing on Windows

Read help files for it
