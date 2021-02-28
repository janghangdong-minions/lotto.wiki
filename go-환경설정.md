# go env setting for mac
- 1. go 설치 완료후 터미널에서 go env 를입력하면 go와 관련된 환경변수 들을 확인할 수 있다.(사진첨부)
- 2. GOPATH 를 설정하자.

GOPATH 란 작업 파일들이 들어갈 디렉토리를 의미하며 사용자의 프로젝트 뿐만 아니라 수많은 오픈 소스 코드들을 내려 받을 경우에 저장되는 공간.
- 3. GOPATH를 설정하기전, 앞으로 go 를 작업할 디렉토리를 생성해야한다.
```sh
mkdir /Users/$USERNAME/goWorkSpace
```
로 디렉토리를 하나생성하고, 디렉토리안에 src,pkg,bin 이라는 3개의 디렉토리를 생성한다.  
- 4. go 작업 디렉토리를 생성했다면, 이제 GOPATH를 설정하자 /Users 디렉토리에있는 .bash_profile 에 (혹은 .bashrc) 

* vim ./bash_profile 
export GOPATH=/home/$USERNAME/goWorkSpace
export GOBIN=$GOPATH/bin
export PATH=$PATH:$GOBIN
를 넣고,
source .bash_profile(.bashrc) 를 실행

- * 혹은 개인설정으로 init.bash 를 만들어서, .bash_profile에 source ~/init/init.bash (디렉토리를 생성한뒤) 입력후 
init.bash 에서 환경설정을 해주어도 된다 .

- 5. go env를 실행해서 환경변수를 확인한다.
- 6. 이전에 만든 goWorkSpace/src 안에 go파일을 생성한후 테스트를 진행한다.

