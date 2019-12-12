`errors`를 띄우기 위해선 **변수의 이름이 `block_id`가 되야 하기** 때문에 `enum`으로 관리하지 못해 wiki에 적는다.


# Modal Block Id 종류

Modal view를 구성하고 있는 Block들 중, 의미있는 Block에는 `block_id`를 지정해주었다. 

`block_id`를 기준으로 Modal view에 `errors`를 띄울 수 있다.

[그림 `errors` 예시]


![erros 예시](https://user-images.githubusercontent.com/21075774/70682481-5e63b200-1ce2-11ea-9d4f-0940b7b3eb9c.png)

각 Modal view에서 사용하는`block_id`는 다음과 같다.

## RetrieveResponse

- `start_hour_block` : 조회 시작 시각 `input option`
  - 입력 시간 오류 시 에러 `block_id`로 사용!
- `start_minute_block` : 조회 시작 분 `input option`
- `end_hour_block` : 조회 끝 시각 `input option`
- `end_minute_block` : 조회 끝 분 `input option`
- `datepicker_block` : 조회 날짜 선택하는 `datepicker`