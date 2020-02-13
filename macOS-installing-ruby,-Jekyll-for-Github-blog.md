Reference : https://jekyllrb.com/docs/installation/macos/

# ### Install Command Line Tools
First, you need to install the command-line tools to be able to compile native extensions, open a terminal and run:
```
xcode-select --install
```

# Install Ruby
Jekyll requires Ruby > 2.4.0. macOS Catalina 10.15 comes with ruby 2.6.3, so you’re fine. If you’re running a previous macOS system, you’ll have to install a newer version of Ruby.
```# Install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  

brew install ruby
```

```
export PATH=/usr/local/opt/ruby/bin:$PATH >> ~/.zshrc
```

```
which ruby
# /usr/local/opt/ruby/bin/ruby  

ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

```
# Install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install rbenv and ruby-build
brew install rbenv

# Setup rbenv integration to your shell
rbenv init

# Check your install
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
```

```
rbenv install 2.6.3
rbenv global 2.6.3
ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

```
gem install --user-install bundler jekyll
```

```
ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

```
#export PATH=$HOME/.gem/ruby/X.X.0/bin:$PATH
export PATH=$HOME/.gem/ruby/2.6.0/bin:$PATH >> ~/.zshrc
```

```
gem env
```

```
sudo gem install bundler
sudo gem install -n /usr/local/bin/ jekyll
```
