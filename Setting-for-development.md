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
 - {GOPATH}/src/{project.git}
 - ex) /User/pasumaru/go/src/spary_go

## MySQL setting
 - Be read 'db/init.go'

## Tools for TDD
 - install fswatch
   - brew install fswatch
 - create db for test
   - mysql -u root -p < db/init.sql
   - mysql -u root -p < db/create_table.sql
