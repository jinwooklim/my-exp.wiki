### 설치  
sudo apt-get install unrar  

### 모든 rar 파일을 한 곳에  
for file in *.rar; do unrar e "$file"; done

### 모든 rar 파일을 각각에  
for file in *.rar; do unrar x "$file"; done