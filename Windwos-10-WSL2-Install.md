# WSL2 설치
1. bios에서 cpu virtualization 켜져 있는지 확인  
2. powershell에서 `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
3. powershell에서 `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
4. https://docs.microsoft.com/ko-kr/windows/wsl/wsl2-kernel 에서 msi 파일 설치
5. powershell에서 `wsl --set-default-version 2`
6. Mircosoft Store에서 linux 배포판 설치 및 user 설정
7. powershell에서 wsl -l -v로 wsl2로 설치되었는지 확인
8. 사용 !
  
  

# WSL2 CUDA
1. https://developer.nvidia.com/cuda/wsl