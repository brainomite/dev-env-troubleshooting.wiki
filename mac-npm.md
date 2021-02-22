# Macs and NPM

TOC
1. [Unable to install packages globally](#unable-to-install-packages-globally)

## Unable to install packages globally

### Symptoms

When attempting to install a package, the following error is observed:
`Error: EACCESS: permission denied. access '/usr/local/lib/node_modules'`

### Diagnosis

Node was installed manually, not via NVM

### Solution

1. Validate if NVM is installed
  1. run `nvm --version`


