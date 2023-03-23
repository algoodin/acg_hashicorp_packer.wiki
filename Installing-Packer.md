# Linux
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

`sudo mv packer /usr/bin`

4. Build images
You can now get started building images!



