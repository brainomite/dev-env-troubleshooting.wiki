## NVM installation issues

### nvm not detected after install by brew

#### Symptom

`nvm -v` returns 'command not found: nvm'

#### Solution

1.  Close and reopen the terminal. This may be all that is necessary.
2.  Proceed accordingly depending on if the shell is 'zsh' or 'bash'.
3.  If shell is unknown, run `echo $ZSH_VERSION`, if it returns a version
    number, the shell is zsh, otherwise it is bash
4.  If shell is ZSH run `cat ~/.zshrc`
    1.  If any of the following are true, proceed to next step.
        - If it doesn't exist
        - If it is a directory, delete it
        - If there is output, check for the occurrence of the following code
          block, if it exists, the solution is not yet known
          ```
          export NVM_DIR="$HOME/.nvm"
          [ -s "$NVM_DIR/nvm.sh" ] && .
          "$NVM_DIR/nvm.sh" # This loads nvm
          ```
    2.  run
        ```
        echo '# nvm setup\nexport NVM_DIR="$HOME/.nvm"\n[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm' >> ~/.zshrc
        ```
5.  If shell is bash run `cat ~/.bashrc`
    1.  If any of the following are true, proceed to next step.
        - If it doesn't exist
        - If it is a directory, delete it
        - If there is output, check for the occurrence of the following code
          block, if it exists, the solution is not yet known
          ```
          export NVM_DIR="$HOME/.nvm"
          [ -s "$NVM_DIR/nvm.sh" ] && .
          "$NVM_DIR/nvm.sh" # This loads nvm
          ```
    2.  run
        ```
        echo '# nvm setup\nexport NVM_DIR="$HOME/.nvm"\n[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm\n[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion" # This loads nvm bash_completion' >> ~/.bashrc`
        ```
6.  Close and reopen the terminal
