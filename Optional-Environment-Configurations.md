Since it will take a lot of time to write templates, it makes sense to configure our Vim environment to help out with that -- specifically with default tab settings and syntax highlighting.

1. Grab a preconfigured .vimrc

`curl https://raw.githubusercontent.com/linuxacademy/content-hashicorp-packer/master/env/vimrc -o ~/.vimrc`

This is specifically set up to use **four spaces** for tabbing for better readability on screen. If you prefer to use two spaces for tabs or another setup, be sure to adjust accordingly.

We also want to be certain we can experience these syntax benefits with our HCL formulas, not just our JSON ones. For this, we can add the 'vim-hcl' Vim plugin, which configures syntax highlighting for HCL files:

`mkdir -p ~/.vim/pack/jvirtanen/start`

`cd ~/.vim/pack/jvirtanen/start`

`git clone git://github.com/jvirtanen/vim-hcl.git`


Wrap Up

- Enable syntax highlighting for easier template writing and reading
- Add the `vim-hcl` plugin to Vim to add syntax highlighting support for HCL files