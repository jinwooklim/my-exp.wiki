1. bios에서 cpu virtualization 켜져 있는지 확인  
2. powershell에서 `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
3. powershell에서 `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
4. powershell에서 `wsl --set-default-version 2`
5. Mircosoft Store에서 linux 배포판 설치 및 user 설정
6. powershell에서 wsl -l -v로 wsl2로 설치되었는지 확인
7. 사용 !