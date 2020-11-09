### Reference  
* [https://medium.com/@hjgraca/using-wsl2-visual-studio-code-for-jekyll-blogging-on-windows-10-99489deb4650](https://medium.com/@hjgraca/using-wsl2-visual-studio-code-for-jekyll-blogging-on-windows-10-99489deb4650)
* Jekyll --version 에러 발생시 `gem install rake && bundle install`  

### WSL2 ubuntu 20.04에서의 실행 명령어  

1. sudo apt-get update -y && sudo apt-get upgrade -y
2. sudo apt install ruby
3. ruby -v
4. sudo gem update
5. sudo gem install bundler
6. sudo apt-get install ruby-dev build-essential dh-autoreconf
7. sudo gem install jekyll
8. bundle exec jekyll serve