Docker Hub에서 빌드가 완료되면 Slack 채팅방에 알림을 주는 webhook 

[https://github.com/ehazlett/slack-dockerbuild](https://github.com/ehazlett/slack-dockerbuild)를 사용

## 사용방법

### webhook 서버 시작

```shell
$ docker run --name dockerbuild-bot -d -p 8080:8080 -e CHANNEL=#deploy -e URL=https://rorlab.slack.com/services/hooks/incoming-webhook?token=토큰값 ehazlett/slack-dockerbuild
```

여기서 CHANNEL은 메시지가 들어갈 채널. URL을 슬랙에서 얻은 incomming hook URL

### Docker Hub 설정

webhook에 다음 URL을 추가

```
http://rorla.rorlab.org:8080/notify
```

추가후 테스트 해보면 슬랙에서 메시지가 오는것을 알 수 있다.