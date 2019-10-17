# Setup a development machine

## Mac version

### Install [Homebrew](https://brew.sh/) for package management

Homebrew is not the only package manager for Macintosh (Apple) machines, but is very popular. If you think that you can achieve the same result using a different tool for package management, please feel free to use it.

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install [nvm](https://github.com/nvm-sh/nvm)(NodeJS Version Manager)

NVM will help us choose which version of NodeJS to install and to use.

`brew install nvm`

After installing with brew, you might need some additional steps:
`mkdir ~/.nvm`

Edit your `~/.bash_profile` (or other shell config you might use):

```bash
export NVM_DIR=~/.nvm
source $(brew --prefix nvm)/nvm.sh
```

### Install NodeJS

At the moment of this writing, NodeJS v.10 was the latest LTS version so we will install and use that one. 

```bash
nvm install 10
nvm use 10
```

If you do `node --version` you should see `v10.16.3` or whatever is the latest. If you get an error to delete prefix, then you might need to run the command suggested by Brew, something like: `nvm use --delete-prefix v10.16.3`.

### Install [React-native](https://facebook.github.io/react-native/)

We will install it using classic CLI, not using Expo. Expo is cool, but if our client wants to use some APIs that are not covered by Expo, then we cannot use native modules. We will go the classic way now.

#### Install [yarn](https://yarnpkg.com/lang/en/)

This is a dependency management tool for the NodeJS.
This might also install `node`, in case you don't have it installed already.

`brew install yarn`

#### Install [Watchman](https://facebook.github.io/watchman/)

This is a file system watcher that is used to perform actions when files change. In this case, does hot reload and some other goodies.

`brew install watchman`

#### Install Java 8 from OpenJDK

We need Java. Java is everywhere :)

```bash
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk8
```

#### Install the React Native CLI (finnaly to what we care about)

`npm install -g react-native-cli`

### Install Android Studio and Android SDK

This is going to take a while and a lot of your network bandwith, so get a coffee and be ready.

A few particular options to choose when installing:

* Android SDK
* Android SDK Platform
* Performance (Intel HAXM)
* Android Virtual Device
* Android version 9 (Pie)
* Android SDK Platform 28
* Google APIs Intel x86 Atom System Image
* Android SDK Build-Tools v. 28.0.3

#### Setup your environment variables

In your `~/.bash_profile` or `$HOME/.bashrc` config file:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Now source your config file `source $HOME/.bash_profile`


#### And finnaly you can checkout the project



