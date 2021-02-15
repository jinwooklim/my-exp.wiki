직접 설치가 아닌, conda 환경에서 cuda를 추가 하고 싶을 때  

`(conda-env) user@user-All-Series:~$ conda install cudatoolkit`  

를 사용하자.

pytorch의 경우에 conda가 기본 패키지 관리자이므로 이 방법을 사용하면 대부분 해결 할 수 있다.  

하지만, tensorflow의 경우에는 pip가 기본 패키지 관리자이므로 최신 버전과 맞지 않는 등 문제가 있을 수 있다.  