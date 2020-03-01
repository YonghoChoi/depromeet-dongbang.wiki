# Install Dongbang api

동방 API 서버를 설치하기 위해서는 다음 항목들이 필요합니다.

- 몽고 DB
- api 서버 바이너리
- api 서버 설정 파일

## Windows

1. 몽고 DB 설치 파일 다운로드 페이지에서 MSI 파일을 다운로드 받습니다.
![mongo install](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/mongo_install.png)
1. 다운로드 받은 파일로 설치를 진행합니다.
1. [Release](https://github.com/YonghoChoi/depromeet-dongbang/releases) 페이지에서 최신 버전의 dongbag api 바이너리를 다운로드 받습니다.
![dongbang release](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_release.png)
1. 압축 해제 후 dongbang.exe 파일을 실행합니다.
![dongbang api](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_api.png)

## Mac

1. 몽고 DB를 설치합니다. (설치 과정 생략)
1. [Release](https://github.com/YonghoChoi/depromeet-dongbang/releases) 페이지에서 최신 버전의 dongbag-api-darwin-x-x.tar.gz 바이너리를 다운로드 받습니다.
  ![dongbang release](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_release2.png)
1. 터미널을 열고 압축 파일위치로 이동한 후 아래 명령으로 압축을 해제합니다.
```
tar czvf dongbag-api-darwin-x-x.tar.gz
```
1. 압축을 해제한 디렉토리로 이동한 후 다음 명령을 입력하여 dongbang-api를 실행합니다.
```
./dongbang-api
```
1. 실행하고나면 신뢰할 수 없는 앱이라는 오류가 발생합니다.
  ![dongbang release](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/undefined-app.png)
1. Mac의 시스템 환경설정 -> 보안 및 개인 정보 보호 -> 일반 탭으로 이동하면 아래와 같은 메시지가 표시됩니다.
  ![dongbang release](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/system-setting.png)
1. 확인 없이 허용 버튼을 클릭하여 앱을 허용합니다.
1. 이전과 동일하게 dongbang-api를 실행합니다.
```
./dongbang-api
```
1. 아래 경고창이 나타나면 열기를 눌러 실행합니다.
  ![dongbang api](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/open-app.png)
1. 아래 그림과 같이 정상적으로 실행됩니다.
  ![dongbang api](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/exec-dongbang-api.png)
