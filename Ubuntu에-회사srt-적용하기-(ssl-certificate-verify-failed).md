Reference :  
Ubuntu에서 ssl certificate verify failed 에러시 설정 (인증서 등록)  
https://nillk.github.io/2016/07/15/Ubuntu-ssl-certificate-verify-failed/  

1. /usr/share/ca-certificates 위치에 인증서를 위한 폴더를 하나 만들기  
`
sudo mkdir /usr/share/ca-certificates/extra
`

2. 회사에서 발급한 인증서를 1에서 만든 폴더로 옮김  
`
sudo cp foo.crt /usr/share/ca-certificates/extra/foo.crt
`

3. 우분투가 해당 인증서 파일의 경로를(/usr/share/ca-certificates를 기준으로 상대경로) /etc/ca-certificates.conf에 추가하게 만듬  
`
sudo dpkg-reconfigure ca-certificates
`