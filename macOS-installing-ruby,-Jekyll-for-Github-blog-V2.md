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
   ...
   ...
   ```

4. ```bash
   $ rbenv install 2.6.6
   ```

5. ```bash
   $ rbenv versions
   system
   * 2.6.4 (set by /Users/idong-uk/Documents/git/jojoldu.github.io/.ruby-version)
   ```

6. ```bash
   $ rbenv global 2.6.6
   ```

7. ```bash
   $ open ~/.zshrc
   ```

8. 추가

   ```bash
   [[ -d ~/.rbenv  ]] && \
     export PATH=${HOME}/.rbenv/bin:${PATH} && \
     eval "$(rbenv init -)"
   ```

9. ```bash
   $ source ~/.zshrc
   ```

10. ```bash
    $ gem install bundler jekyll
    ```

11. My.github.io 폴더로 이동

12. ```bash
    $ bundle  
    ```

13. ```bash
    bundle exec jekyll serve  
    ```

