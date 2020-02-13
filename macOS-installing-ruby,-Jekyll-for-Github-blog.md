Reference:  
https://devinlife.com/howto/  
https://jekyllrb.com/docs/installation/macos/  
https://jetalog.net/85  
https://zoomkoding.github.io/gitblog/2019/08/18/git-blog-2.html  
https://desiredpersona.com/install-jekyll-on-macos/  
http://dawoonjeong.com/gitpages_with_jekyll_01/  
https://medium.com/@hisa_py/jekyll-with-asdf-ruby-fix-ruby-ffi-loaderror-on-macos-high-sierra-c302f0567e9b  


# Install Command Line Tools
First, you need to install the command-line tools to be able to compile native extensions, open a terminal and run:
```
xcode-select --install
```


# Install Ruby
Jekyll requires Ruby > 2.4.0. macOS Catalina 10.15 comes with ruby 2.6.3, so you’re fine. If you’re running a previous macOS system, you’ll have to install a newer version of Ruby.
# With Homebrew
To run the latest Ruby version you need to install it through Homebrew.
```# Install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  
brew install ruby
```

Add the brew ruby path to your shell config :
```
export PATH=/usr/local/opt/ruby/bin:$PATH >> ~/.zshrc
```

Then relaunch your terminal and check your updated Ruby setup:
```
which ruby
# /usr/local/opt/ruby/bin/ruby  
ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

# With rbenv
People often use rbenv to manage multiple Ruby versions. This is very useful when you need to be able to run a given Ruby version on a project.
```
# Install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install rbenv and ruby-build
brew install rbenv
```

.bash_profile (혹은 사용하는 터미널의 초기 환경 설정 파일 .zshrc)에 아래 명령어를 추가합니다.
```
eval '"$(rbenv init -)"' >> ~/.zshrc
```  

# Setup rbenv integration to your shell
```
rbenv init
```

```
# Check your install
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
```

Restart your terminal for changes to take effect. Now you can install the Ruby version of our choice, let’s go with current latest stable Ruby:
```
rbenv install 2.6.3
rbenv rehash
rbenv global 2.6.3
ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

# Install Jekyll
Now all that is left is installing Bundler and Jekyll.
## Local Install
```
gem install --user-install bundler jekyll  
gem install --user-install ffi
```
and then get your Ruby version using

```
ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580)
```

Then append your path file with the following, replacing the X.X with the first two digits of your Ruby version.
```
#export PATH=$HOME/.gem/ruby/X.X.0/bin:$PATH
export PATH=$HOME/.gem/ruby/2.6.0/bin:$PATH >> ~/.zshrc
```

To check that your gem paths point to your home directory run:
```
gem env
```
And check that GEM PATHS: points to a path in your home directory  

# Global Install
On Mojave (10.14)
Because of SIP Protections in Mojave, you must run:
```
sudo gem install bundler
sudo gem install -n /usr/local/bin/ jekyll
```  

# Ruby 버전 변경
아래 명령어를 이용해 원하는 버전을 지정할 수 있습니다.
```
$ rbenv global 2.4.4 # 시스템 전역의 버전을 지정합니다.
$ rbenv local 2.3.2  # 현재 디렉토리에서 사용할 버전을 특정합니다.
```