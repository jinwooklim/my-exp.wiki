참조 : https://macnews.tistory.com/767  
On : 최적화  
Off : 원래대로 복구  

### Quick Look
* On  
`defaults write -g QLPanelAnimationDuration -float 0;killall Finder`
* Off  
`defaults delete -g QLPanelAnimationDuration;killall Finder`

### Dock
* On  
`defaults write com.apple.Dock autohide-delay -float 0; killall Dock`
* Off  
`defaults delete com.apple.dock autohide-delay;killall Dock`
* More Optimize (0대신 0.1, 0.2를 넣어도 됨)  
`defaults write com.apple.dock autohide-time-modifier -float 0;killall Dock`
* Optimize Off  
`defaults delete com.apple.dock autohide-time-modifier;killall Dock`

### Launchpad Show
* On  
`defaults write com.apple.dock springboard-show-duration -int 0;killall Dock`
* Off  
`defaults delete com.apple.dock springboard-show-duration`

### Launchpad Hide
* On  
`defaults write com.apple.dock springboard-hide-duration -int 0;killall Dock`
* Off  
`defaults delete com.apple.dock springboard-hide-duration;killall Dock`

### Mission Control
* On  
`defaults write com.apple.dock expose-animation-duration -float 0;killall Dock`
* Off  
`defaults delete com.apple.dock expose-animation-duration;killall Dock`

### 파일 저장 대화상자 (Save dialog), _**Restart 필요**_
* On  
`defaults write -g NSWindowResizeTime -float 0.01`
* Off  
`defaults delete -g NSWindowResizeTime`

### 팝업 창, _**Restart 필요**_
* On  
`defaults write -g NSAutomaticWindowAnimationsEnabled -bool FALSE`
* Off  
`defaults delete -g NSAutomaticWindowAnimationsEnabled`