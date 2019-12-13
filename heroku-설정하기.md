# heroku 설정하기

`https`를 사용하기 위해 서버는 빠르게 설정할 수 있는 `heroku`를 사용하기로 결정했다.



## heroku 동작 방식

`heroku`는 `Github`와 연동해 사용된다. 기존의 `git repository`에 `heroku` 전용 원격 저장소를 추가해서 그 저장소에 코드를 `push`하면 빌드부터 배포까지 완료된다.



그럼 이제 `git repository`에 `heroku remote`를 추가해보자.

- [cli 다운로드](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#1-heroku-cli-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
- [cli 로그인](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#2-heroku-cli%EB%A1%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8%ED%95%98%EA%B8%B0)
- [app 만들기](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#3-heroku-app-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- [배포하기](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#4-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)
- [로그 확인하기](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#5-%EB%A1%9C%EA%B7%B8-%ED%99%95%EC%9D%B8%ED%95%98%EA%B8%B0)
- [config Vars 설정하기](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#6-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98environment-variable-%EC%84%A4%EC%A0%95-%EB%B0%8F-%ED%99%95%EC%9D%B8%ED%95%98%EA%B8%B0)
- [cli 연결 앱 변경하기](https://github.com/woowahan-hee-three/woowa-reservation/wiki/heroku-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#7-heroku-cli%EC%9D%98-%EC%97%B0%EA%B2%B0-app-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0)

## 1. heroku cli 다운로드

`heroku`에서 앱을 배포하는 방법은 두 가지가 있는데 하나는 `Github`를 직접 연동하는 것이고, 다른 하나는 `heroku cli`를 사용하는 것이다.

`Github`를 직접 연동하면 `heroku` 홈페이지의 대시보드에서 버튼으로 배포를 할 수 있지만 무료버전에선 `log`를 볼 수 없고 `GUI`가 없는 환경에서는 사용할 수 없기 때문에 우린 `heroku cli`를 이용해 배포를 하기로 결정했다.



`heroku cli`는 [여기서](https://devcenter.heroku.com/articles/heroku-cli) 다운받을 수 있고 `terminal`로는 다음과 같이 받을 수 있다.

```bash
// MacOS
$ brew tap heroku/brew && brew install heroku

// Ubuntu 16+
$ sudo snap install --classic heroku
```

그 외 방법은 [위의 링크](https://devcenter.heroku.com/articles/heroku-cli)에서 확인할 수 있다.




## 2. heroku cli로 로그인하기

본인 계정의  `app`에 접근하기 위해선 `heroku cli`에 로그인을 해야한다. 처음 한 번만 로그인을 해놓으면 되며 로그인 방식은 [여기서](https://devcenter.heroku.com/articles/heroku-cli#getting-started) 확인할 수 있다.



로그인 방식은 두가지며 브라우저를 이용하는 것과 터미널을 이용하는 방법이 있다.



```bash
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/***
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com
```

해당 명령어 이후 아무 키를 누르면 브라우저가 열려서 로그인을 할 수 있다.



```bash
$ heroku login -i
heroku: Enter your login credentials
Email: me@example.com
Password: ***************
Two-factor code: ********
Logged in as me@heroku.com
```

브라우저를 사용할 수 없을 때 이용하는 방법이며 비밀번호가 보안되지 않고 나오기 때문에 주의해서 사용해야 한다.




## 3. heroku App 만들기

이제 [`heroku App`을 만들 수 있다.](https://devcenter.heroku.com/articles/git#creating-a-heroku-remote) `git 프로젝트` 안으로 들어가서 다음의 명령어들로  `App`을 만들 수 있는데 만들 수 있는 방법은 두 가지다.

1. 새로운 `App` 만들기

   다음의 명령어로 프로젝트를 기준으로한 새로운 `App`을 만들 수 있다. 

   ```bash
   $ heroku create [App 이름]
   ```

   `remote`를 확인하면 `heroku` 가 추가된 것을 알 수 있다. 

   ```bash
   $ git remote -v
   heroku  https://git.heroku.com/App이름.git (fetch)
   heroku  https://git.heroku.com/App이름.git (push)
   ```

2. 기존의 `App`에 연결하기

   미리 만들어놓은 `App`에 연결하고 싶을 수 있다. 그럴땐 아래의 명령어를 통해 `heroku remote`를 추가하면 된다.

   ```bash
   $ heroku git:remote -a App이름
   set git remote heroku to https://git.heroku.com/thawing-inlet-61413.git
   ```

더 많은 정보들은 [위의 링크](https://devcenter.heroku.com/articles/git#creating-a-heroku-remote)에서 확인할 수 있다.




## 4. 배포하기

이제 추가한 `heroku remote`의 `master` 브랜치에 `push`를 하면 [배포가 진행](https://devcenter.heroku.com/articles/git#deploying-code)된다.

```bash
// 현재 master브랜치를 배포
$ git push heroku master
```



배포는 꼭 **`heroku`의 `master` 브랜치**에 해야하기 때문에 현재 브랜치가 `master`가 아니라면 다음과 같이 해야한다.

```bash
$ git push heroku 배포할브랜치:master
```

그럼 배포가 진행된다.  (`heroku`는 테스트 코드가 실패해도 빌드가 성공한다.)  `App`의 `url`은 `heroku` 홈페이지의 본인 `App` 페이지에서 `Open App` 버튼으로 확인할 수 있다.

![heroku setting open app](https://user-images.githubusercontent.com/21075774/70778020-9e9b6100-1dc4-11ea-81f8-d37141f38ca6.png)




## 5. 로그 확인하기

무료버전에서는 따로 쌓인 로그를 확인할 수 없다. 따라서 `heroku cli`에서 실시간 로그를 확인할 수 밖에 없다. *(로그도 파일 저장이 아닌 `print`로 해야한다.)* 로그 확인 명령어는 다음과 같다.

```bash
$ heroku logs
```

마지막 로그를 한 번 출력한다. `--tail` 옵션을 사용해 실시간으로 볼 수 있다.

```bash
$ heroku logs --tail
```




## 6. 환경 변수(Environment Variable) 설정 및 확인하기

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




## 7. heroku cli의 연결 App 변경하기

`heroku`는 하나의 계정으로 여러개의 `App`을 만들 수 있다. 따라서 `heroku cli`로 주로 연결된 `App`을 변경할 수 있다.

```bash
// 현재 계정의 App 목록을 볼 수 있다.
$ heroku apps
=== user@example.org Apps
example
example2
```

```bash
// 주된 App을 변경할 수 있다.
$ heroku config -a 변경할앱이름
```

기타 명령어들은 [여기](https://devcenter.heroku.com/articles/using-the-cli)서 확인할 수 있다.