# developer setting

# go version 1.7.x

## GOPATH, GOROOT setting
 - write in bash (zash)
  - export EDITOR=vi
  - eval "$(direnv hook bash)”
  - export GOPATH=$HOME/go
  - export PATH=$PATH:$GOROOT/bin
  - export GOROOT=''

## make src directory
 - you make directory 'src' in GOPATH directory
 - ex) /User/pasumaru/go/src

## MySQL setting
 - user : root
 - pass : '' (なし）
 - create database scary;