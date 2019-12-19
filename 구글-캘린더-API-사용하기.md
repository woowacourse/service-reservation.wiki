# 구글 캘린더 API 사용하기

구글 캘린더에 접근해서 생성/수정/삭제를 해야하기 때문에 해당 API를 사용할 수 있도록 설정하려고 한다.



## Google Cloud Platform 설정하기

모든 구글 API를 사용하기 위해선 Google Cloud Platform을 이용해야 한다. 우선 https://console.cloud.google.com/ 로 들어간다.

> Google Clude Platform을 사용하기 위해선 구글 계정에 결제 수단을 입력해야 한다. 먼저 입력하자.

봇에서 필요한 것은 `사용자 인증 정보`의 `서비스 계정 키` 이다. 아래로 들어가서 `사용자 인증 정보 만들기`에서 `서비스 계정 키`를 클릭해서 만들자.

![calendar_1](https://user-images.githubusercontent.com/21075774/71144343-076d5800-2261-11ea-9a69-0c8de5a78216.png)
![calendar_2](https://user-images.githubusercontent.com/21075774/71144361-19e79180-2261-11ea-839c-5f4f9aae2a8a.png)



서비스 계정을 선택하고 `JSON`으로 만든다.

![calendar_3](https://user-images.githubusercontent.com/21075774/71144371-2835ad80-2261-11ea-8206-7d4d3691c180.png)

생성하게되면 `json`파일이 컴퓨터에 저장되고 서비스 계정 키를 확인할 수 있다.


**생성된 `json` 파일을 프로젝트의 `resource` 폴더 밑에 `credentials.json`으로 추가하고 실행한다.**

![calendar_7](https://user-images.githubusercontent.com/21075774/71144534-b5790200-2261-11ea-8bbc-d05b459c5ae9.png)

`credentials.json` 파일은 ***절.대*** github에 올리면 안된다. 히스토리로도 남기면 안된다.

> 남기면 재발급 고고

## 캘린더에 (봇이 사용할) 사용자 추가하기

이제 봇은 위에서 발급한 서비스 계정 키를 가지고 캘린더에 접근할 것이다. 따라서 우리가 사용할 캘린더에 사용자로 봇을 추가해주는 작업을 하자.



발급받은 서비스 계정 키 `json`파일을 보면 `client_email`이 있다. 그 키의 값은 봇이 사용하게될 이메일이다. 때문에 해당 이메일을 사용자로 넣어주면 된다.

![calendar_4](https://user-images.githubusercontent.com/21075774/71144387-3683c980-2261-11ea-8130-12aeda663fa2.png)



사용자를 추가하는 방법은 간단하다. 우선 캘린더 페이지로 간 후 설정 버튼을 누르자

![calendar_5](https://user-images.githubusercontent.com/21075774/71144397-41d6f500-2261-11ea-98ac-4c2b1c984cdb.png)



사용하고자 하는 캘린더를 선택하고 `client_email`에 해당하는 이메일을 사용자로 새로 추가하면 된다.

![calendar_6](https://user-images.githubusercontent.com/21075774/71144459-6d59df80-2261-11ea-9b10-9c123470f7ea.png)

이때 권한은 일정변경으로 해야지 수정/삭제가 가능하다.