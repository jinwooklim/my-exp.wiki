유틸 설치

1. `apt install cifs-utils`



폴더 만들고 마운트하기

1. `mkdir [마운트할폴더]`
2. sudo mount -t cifs //xxx.xxx.xxx.x/[폴더이름] [마운트할폴더] -o user=[user이름],pass=[PW],rw,
3. mount error(95) Operation not supported 에러가 난다면,
   sudo mount -t cifs //xxx.xxx.xxx.x/[폴더이름] [마운트할폴더]-o user=[user이름],pass=[PW],rw,vers=1.0



재부팅 시에도 자동으로 연결하기

1. `vim /etc/fstab`
2. 파일 맨 아래에 적기
   //xxx.xxx.xxx.x/[폴더이름] [마운트할폴더] cifs user=[user이름],pass=[PW],rw,vers=1.0 0 0