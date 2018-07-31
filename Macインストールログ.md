# Install: HomeBrew
```
log/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
```
brew install git
brew cask install visual-studio-code slack google-chrome firefox vagrant virtualbox github
```
# Install: NodeBrew
```
brew install nodebrew
nodebrew setup
nodebrew install-binary v8.8.1
nodebrew use v8.8.1
cd ~
echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH'>>.bash_profile
source ~/bash_profile
```