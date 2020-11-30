macOS가 전반적으로 zsh를 쓰면서 설정하는게 조금 바뀌었더라, 따라서 뛰어나신 분들의 글을 보고 하나로 모았다.



### Reference

https://jojoldu.tistory.com/288
https://popcorn16.tistory.com/56



### Contents

1. ```bash
   $ brew update
   $ brew install rbenv ruby-build
   ```

2. ```bash
   $ rbenv versions
   system (set by /Users/idong-uk/.rbenv/version)
   ```

3. ```bash
   $ rbenv install -l
   ...
   2.6.6
   ...
   ...
   ```

4. ```bash
   $ rbenv install 2.6.6
   ```

5. ```bash
   $ rbenv versions
   * system (set by /Users/jinwooklim/.rbenv/version)
     2.6.6
   ```

6. ```bash
   $ rbenv global 2.6.6
   ```

7. ```bash
   $ rbenv versions
     system
   * 2.6.6 (set by /Users/jinwooklim/.rbenv/version)
   ```

8. ```bash
   $ open ~/.zshrc
   ```

9. .zshrc에 아래 내용 추가

   ```bash
   ...
   ...
   [[ -d ~/.rbenv  ]] && \
     export PATH=${HOME}/.rbenv/bin:${PATH} && \
     eval "$(rbenv init -)"
   ```

10. ```bash
    $ source ~/.zshrc
    ```

11. ```bash
    $ gem install bundler jekyll
    ```

12. My.github.io 폴더로 이동

13. ```bash
    $ bundle
    ```

14. ```bash
    $ bundle exec jekyll serve
    ```



