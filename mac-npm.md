# Macs and NPM

TOC
1. [Unable to install packages globally](#unable-to-install-packages-globally)

## Unable to install packages globally

### Symptoms

When attempting to install a package, the following error is observed:
`Error: EACCESS: permission denied. access '/usr/local/lib/node_modules'`

### Diagnosis
1. run `which node`

If the result is `/usr/local/bin/node`, node was installed manually, not via NVM


### Solution

1. Validate if NVM is installed
    1. run `nvm --version`
    2. install if necessary note some students are on bash and others are on zsh
2. run `nvm ls` 
    1. if node isn't installed, `nvm install --lts`
3. close and re-open terminal
4. The problem should be resolved



