Reference : https://avengersrhydon1121.tistory.com/245  

1. zsh 설치
```
# zsh 설치하기 brew install zsh  
# zsh 설치경로 확인하기 which zsh  
# 기본 shell 변경하기 chsh -s $(which zsh)
```
기본 쉘이 변경되지 않을 경우 아래 에러
```
chsh: /usr/local/bin/zsh: non-standard shell
```
```
sudo vim /etc/shells
맨 아래에 `which zsh`했을때의 결과를 추가 후 저장
```

2. oh-my-zsh 설치
```
# wget curl 설치  
brew install curl  
# oh-my-zsh 설치  
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```
