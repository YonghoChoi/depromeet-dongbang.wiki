# 개요
이 문서는 동방 프로젝트를 함께 개발하는 개발자들을 위한 문서입니다. 
문서의 가이드를 진행하기 전에 PC에 dongbang api가 설치되어 있어야합니다.
준비가 되지 않은 경우 [Getting Start](https://github.com/YonghoChoi/depromeet-dongbang/wiki/Getting-Start)를 참고하여 진행하시기 바랍니다.

# Postman 사용 가이드
개발자들 간에는 사전에 Postman Team Workspace가 공유되어 있습니다. 다음 가이드는 이를 전제로 진행합니다.

## Endpoint 설정
1. dongbang api를 실행합니다.
![](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_api.png)
1. Postman 실행 후 Environments 설정을 선택합니다.
![](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_postman_1.png)
1. depromeet-dongbang을 선택합니다.
![](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_postman_2.png)
1. endpoint의 CURRENT VALUE 항목에 localhost:8000 값을 입력하고 Update 버튼을 클릭합니다.
![](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_postman_3.png)
1. 최초 사용자 로그인 API를 사용하여 정상 동작 테스트합니다.
![](https://github.com/YonghoChoi/depromeet-dongbang/blob/master/img/dongbang_postman_4.png)