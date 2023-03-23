> Scenario: You are the newest engineer on the DevOps team and need to do the following
> * You need to get your new workstation up to speed.
> * Packer has been installed, but you need to add some supporting plugins
> * At least one plugin will require Go modules to download


# Add Windows Plugin

_Add the `packer-provisioner-windows-update` plugin_

1. Download the appropriate binary from the plugin repository:

`wget https://github.com/rgl/packer-provisioner-windows-update/releases/download/v0.9.0/packer-provisioner-windows-update-linux.tgz`

2. Expand the file:

`tar zxvf packer-provisioner-windows-update-linux.tgz`

3. Make the binary executable:

`chmod +x packer-provisioner-windows-update`

4. Create the necessary plugins directory:

`mkdir -p ~/.packer.d/plugins`

5. Move the binary:

`mv packer-provisioner-windows-update ~/.packer.d/plugins/`


# Add ARM builder plugin dependencies

_Install Go directly from Google, and then install the `kpartx` and `qemu-user-static` packages_

1. Download and install a version of Go newer than 1.11.0:

`wget https://go.dev/dl/go1.18.3.linux-amd64.tar.gz`

`sudo tar -C /usr/local -xzf go1.18.3.linux-amd64.tar.gz`

`export PATH=$PATH:/usr/local/go/bin`

2. Install the other module dependencies:

`sudo apt install kpartx qemu-user-static`


# Add the ARM builder plugin

_Add the `packer-builder-arm-image` plugin using Go modules_

1. Pull down the repository:

`git clone https://github.com/solo-io/packer-builder-arm-image.git`

2. Change directory:

`cd packer-builder-arm-image`

3. Build the module:

`go mod download`

`go build`

_(It may take several minutes for each command to finish running.)_

4. Move the resulting binary:

`mv packer-plugin-arm-image ~/.packer.d/plugins/`

5. Clean up your home directory when finished:

`cd`

`rm -rf packer-*`

`sudo rm -rf go*`