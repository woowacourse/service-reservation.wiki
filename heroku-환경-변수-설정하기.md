# heroku 환경 변수 설정하기


`heroku`에서 `Config Vars(환경 변수)`를 [설정](https://devcenter.heroku.com/articles/config-vars)할 수 있다. `heroku` 홈페이지의 `App` 페이지에서 `Setting 탭`에서 설정할 수 있다.

![heroku setting config vars 1](https://user-images.githubusercontent.com/21075774/70778075-c4c10100-1dc4-11ea-84aa-546eec3f9e3e.png)

![heroku setting config vars 2](https://user-images.githubusercontent.com/21075774/70778104-d1455980-1dc4-11ea-85a4-4fb69efdffac.png)

여기서 추가하면 된다.



`heroku cli`에서 `config Vars`를 확인할 수 있다. 아래의 명령어로 확인할 수 있다.

```bash
$ heroku config
=== 앱이름 Config Vars
BOT_TOKEN:   값
CALENDAR_ID: 값
TZ:          값
```



물론 `heroku cli`에서 `config Vars`를 추가할 수 있다.

```bash
$ heroku config:set [키]=[값]

// config Vars 삭제
$ heroku config:unset [키]
```

더 자세한 내용은 위의 [링크](https://devcenter.heroku.com/articles/config-vars)에서 확인할 수 있다.