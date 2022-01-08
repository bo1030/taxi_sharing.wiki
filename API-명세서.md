# API 명세서
택시 공유 어플 API 명세서

# /login

## POST

로그인 실행

* 바디

```
{
    "id":"유저id",
    "pw":"비번"
}
```

* 결과
  * 200
    ```
    {
        "JWT": "JWT",
        "nickname":"별명",
        "profile": "프사 주소",
        "manner":"매너점수"
    }
    ```

  * 400
  * 500

# /user

## GET

ID 중복 확인

* 쿼리

    id: 중복확인할ID

* 결과
  * 200

    사용가능

  * 400

    사용 불가

  * 500

## POST

회원가입

* 바디

```
    {
        "username":"ID",
        "pw":"비번",
        "email":"이메일",
        "nickname":"별명",
        "profile": "프사 base64"
    }
```

* 결과
  * 200
  * 400
  * 500

## PUT

나의 정보 수정

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 바디

```
    {
        "pw":"비번",
        "email":"이메일",
        "nickname":"별명",
        "profile": "프사 base64"
    }
```

* 결과
  * 200
  * 400
  * 500

## DELETE

탈퇴

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  * 400
  * 500

# /user/{UID}

## GET

UID의 유저 정보 가져오기

* 바디

```
    {
        "email":"이메일",
        "nickname":"별명",
        "profile": "프사주소",
        "manner": "매너 점수"
    }
```

* 결과
  * 200
  * 400
  * 500

## PUT

매너 점수

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "uid":""
}
```

* 결과
  * 200
  * 400
  * 500

# /user/ban

## GET

차단 목록 불러오기

* 쿼리

* 헤더

* 바디

* 결과
  * 200
  * 400
  * 500

## POST

차단 하기

* 쿼리

* 헤더

* 바디

* 결과
  * 200
  * 400
  * 500

## DELETE

차단 풀기

* 쿼리

* 헤더

* 바디

* 결과
  * 200
  * 400
  * 500

# /waiting-room

## GET

대기실 목록 불러오기

* 쿼리

```
departure_time:출발 시간
departure_address:출발 주소
departure_latitude:출발 위도
departure_longtitude:출발 경도
destination_address:도착 주소
destination_latitude:도착 위도
destination_longtitude:도착 경도
```

* 결과

  * 200

  ```
  {
    "amount": 결과갯수(int),
    "wrooms":[
        {
            "wname":"대기실 이름",
            "wid":"대기실 id"
            "host_name":"호스트 이름"
        },
        ...
    ]
  }
  ```

  * 400
  * 500

## POST

대기실 추가

* 바디

```
{
    "wname":"대기실 이름",
    "host_name":"호스트 이름",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도"
}
```

* 결과

  * 200

  ```
  {
      "wid": "대기실 id",
      "wname":"대기실 이름",
      "host_name": "호스트 이름",
      "status":"상태",
      "generate_time":"생성 시간",
      "departure_time":"출발 시간",
      "departure_address":"출발 주소",
      "departure_latitude":"출발 위도",
      "departure_longtitude":"출발 경도",
      "destination_address":"도착 주소",
      "destination_latitude":"도착 위도",
      "destination_longtitude":"도착 경도"
  }
  ```

  * 400
  * 500

# /waiting-room/{wid}

## GET

대기실 정보 불러오기

* 결과

  * 200

```
{
    "wid":"대기실 id",
    "wname":"대기실이름",    
    "host_name":"호스트이름",
    "amount":"유저 수"
    "users" : [
      {
      	 "uid":"uid1",
      	 "nickname":"nickname1"
      },
      {
      	 "uid":"uid2",
      	 "nickname":"nickname2"
      },
      ...
    ],
    "status":"상태",
    "generate_time":"생성 시간",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도",
    "maximum_number":"최대 인원",
    "current_number":"현재 인원"
}
```

  * 400
  * 500

## POST

대기실 입장

* 바디

```
{
    "wid":"대기실 id",
    "uid":"참가자 id"
}
```

* 결과

  * 200

  ```
  {
      "wid":"대기실 id",
      "wname":"대기실이름",    
      "host_name":"호스트이름",
      "amount":"유저 수"
      "users" : [
        {
        	 "uid":"uid1",
        	 "nickname":"nickname1"
        },
        {
        	 "uid":"uid2",
        	 "nickname":"nickname2"
        },
        ...
      ],
      "status":"상태",
      "departure_time":"출발 시간",
      "departure_address":"출발 주소",
      "departure_latitude":"출발 위도",
      "departure_longtitude":"출발 경도",
      "destination_address":"도착 주소",
      "destination_latitude":"도착 위도",
      "destination_longtitude":"도착 경도",
      "maximum_number":"최대 인원",
      "current_number":"현재 인원"
  }
  ```

  * 400
  * 500

## PUT

대기실 수정

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 바디

```
{
    "wname":"대기실이름", 
    "host_name":"호스트이름",
    "status":"상태",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도",
}
```

* 결과

  * 200

  ```
  {
      "wid":"대기실 id",
      "wname":"대기실이름",    
      "host_name":"호스트이름",
      "amount":"유저 수"
      "users" : [
        {
        	 "uid":"uid1",
        	 "nickname":"nickname1"
        },
        {
        	 "uid":"uid2",
        	 "nickname":"nickname2"
        },
        ...
      ],
      "status":"상태",
      "departure_time":"출발 시간",
      "departure_address":"출발 주소",
      "departure_latitude":"출발 위도",
      "departure_longtitude":"출발 경도",
      "destination_address":"도착 주소",
      "destination_latitude":"도착 위도",
      "destination_longtitude":"도착 경도",
      "maximum_number":"최대 인원",
      "current_number":"현재 인원"
  }
  ```

  * 400
  * 500

## DELETE

대기실 삭제

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  * 400
  * 500

# /waiting-room/{wid}/chatting

## GET

새로운 채팅 받아오기

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 결과

  * 200

    ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
        	{
        		"mid":"메세지 id",
        		"nickname":"닉네임",
        		"text":"채팅 내용",
        		"time":"보낸 시간",
        		"read_count":"읽음 횟수"	
          },
          {
          	"mid":"메세지 id",
            "nickname":"닉네임",
            "text":"채팅 내용",
            "time":"보낸 시간",
            "read_count":"읽음 횟수"
          },
        ...
        ]
    }
    ```

  * 400

  * 500

## POST

채팅 보내기

* 헤더

```
{
    "Aurthorization":"JWT"
}
```

* 바디

```
{
    "text":"채팅 내용",
    "time":"보낸 시간"
}
```

* 결과
  * 200
  * 400
  * 500

# /waiting-room/{wid}/chatting/count

## GET

채팅방 채팅 카운트 불러오기

- 헤더

```
{
    "Aurthorization":"JWT"
}
```

- 결과

  - 200

  ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            ...
        ]
    }
  ```

  - 400
  - 500

## PUT

채팅방 채팅 카운트 수정

- 헤더

```
{
    "Aurthorization":"JWT"
}
```

- 바디

```
{
    "read_time": "읽은시간"
}
```

- 결과

  - 200

  ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            ...
        ]
    }
  ```

  - 400
  - 500

# /payment

## GET

나의 모든 결제정보 받아오기

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디

* 결과
  * 200
```
  { 
    "amount": 개수 (int),
    "payment_info" : [
            {
                "payment":"총 금액",
                "personal payment":"내가 낸 금액",
                "date":"날짜"
            },
            {
                "payment":"총 금액",
                "personal payment":"내가 낸 금액",
                "date":"날짜"
            },
            ...
        ]
  }
```
  * 400
  * 500

# /payment/{wid}

## GET

대기실 결제정보 받아오기

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디

* 결과
  * 200
```
{
    "wid":"대기실 id",
    "wname":"대기실이름",    
    "host_name":"호스트이름",
    "amount":"유저 수"
    "payment":"총 금액",
    "users" : [
      {
         "nickname":"nickname1"
      	 "personal_payment":"각자 낸 돈",
      	 "paid":"냈는지 안 냈는지"
      },
      {
         "nickname":"nickname1"
      	 "personal_payment":"각자 낸 돈",
      	 "paid":"냈는지 안 냈는지"
      },
      ...
    ]
}
```
  * 400
  * 500

## POST

택시 결제 및 더치페이 설정

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "payment" : "총 금액",
    "remainder_payment" : "나머지 금액",
    "taxi_info":"택시 정보",
    "payment_list" : [
      {
      	 "personal_payment":"각자 낸 돈"
      },
      {      
      	 "personal_payment":"각자 낸 돈"  
      },
      ...
    ]
}
```


* 결과
  * 200
```
{
    "wid":"대기실 id",
    "wname":"대기실 이름",    
    "host_name":"호스트 이름",
    "amount":"유저 수"
    "payment":"총 금액",
    "users" : [
      {
      	 "personal_payment":"각자 낸 돈",
      	 "paid":"냈는지 안 냈는지"
      },
      {
      	 "personal_payment":"각자 낸 돈",
      	 "paid":"냈는지 안 냈는지"
      },
      ...
    ]
}
```
  * 400
  * 500

# /payment/{wid}/{uid}

## GET

대기실에서 나의 결제 정보 받아오기

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디

* 결과
  * 200
```
{
    "payment":"총 금액",
    "personal_payment":"내가 낸 금액"
}
```
  * 400
  * 500

## POST

호스트에게 주기

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디

* 결과
  * 200
  * 400
  * 500

# /open-chatting

## GET

채팅방 목록

* 쿼리
```
departure_time:출발 시간
departure_address:출발 주소
departure_latitude:출발 위도
departure_longtitude:출발 경도
destination_address:도착 주소
destination_latitude:도착 위도
destination_longtitude:도착 경도
```
* 결과
  * 200
```
{
	"amount": 결과갯수(int)
	"crooms":[
	  {
		"crname":"채팅방이름",
		"crid":"채팅방 id"
                "hostname":"호스트이름"
	  }
	]

}
```
  * 400
  * 500

## POST

채팅방 생성

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "cname":"채팅방 이름",
    "host_name":"호스트 이름",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도",
    "maximum_number": 최대 인원(int)
}
```

* 결과
  * 200
  ```
  {
    "cid": "채팅방 id",
    "cname":"채팅방 이름",
    "host_name": "호스트 이름",
    "status":"상태",
    "generate_time":"생성 시간",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도",
    "current_number": 인원(int),
    "maximum_number": 최대 인원(int)
  }
  ```
  * 400
  * 500

# /open-chatting/{crid}

## GET

채팅방에서 정보 불러오기

* 결과
  * 200
  ```
    {
        "cid":"채팅방 id",
        "cname":"채팅방이름",    
        "host_name":"호스트이름",
        "maximum_number":"최대 인원",
        "current_number":"현재 인원"
        "users" : [
            {
                "uid":"uid1",
                "nickname":"nickname1"
            },
            {
                "uid":"uid2",
                "nickname":"nickname2"
            },
            ...
        ],
        "status":"상태",
        "generate_time":"생성 시간",
        "departure_time":"출발 시간",
        "departure_address":"출발 주소",
        "departure_latitude":"출발 위도",
        "departure_longtitude":"출발 경도",
        "destination_address":"도착 주소",
        "destination_latitude":"도착 위도",
        "destination_longtitude":"도착 경도",
    }
  ```
  * 400
  * 500

## POST

채팅방 입장

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "wid":"대기실 id",
    "uid":"참가자 id"
}
```

* 결과
  * 200
  ```
    {
        "cid":"채팅방 id",
        "cname":"채팅방이름",    
        "host_name":"호스트이름",
        "maximum_number":"최대 인원",
        "current_number":"현재 인원"
        "users" : [
            {
                "uid":"uid1",
                "nickname":"nickname1"
            },
            {
                "uid":"uid2",
                "nickname":"nickname2"
            },
            ...
        ],
        "status":"상태",
        "generate_time":"생성 시간",
        "departure_time":"출발 시간",
        "departure_address":"출발 주소",
        "departure_latitude":"출발 위도",
        "departure_longtitude":"출발 경도",
        "destination_address":"도착 주소",
        "destination_latitude":"도착 위도",
        "destination_longtitude":"도착 경도",
    }
  ```
  * 400
  * 500

## PUT

채팅방 정보 수정

* 쿼리

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "cname":"채팅방 이름",
    "host_name":"호스트 이름",
    "departure_time":"출발 시간",
    "departure_address":"출발 주소",
    "departure_latitude":"출발 위도",
    "departure_longtitude":"출발 경도",
    "destination_address":"도착 주소",
    "destination_latitude":"도착 위도",
    "destination_longtitude":"도착 경도",
    "maximum_number": 최대 인원(int)
}
```

* 결과
  * 200
  ```
    {
        "cid":"채팅방 id",
        "cname":"채팅방이름",    
        "host_name":"호스트이름",
        "maximum_number":"최대 인원",
        "current_number":"현재 인원"
        "users" : [
            {
                "uid":"uid1",
                "nickname":"nickname1"
            },
            {
                "uid":"uid2",
                "nickname":"nickname2"
            },
            ...
        ],
        "status":"상태",
        "generate_time":"생성 시간",
        "departure_time":"출발 시간",
        "departure_address":"출발 주소",
        "departure_latitude":"출발 위도",
        "departure_longtitude":"출발 경도",
        "destination_address":"도착 주소",
        "destination_latitude":"도착 위도",
        "destination_longtitude":"도착 경도",
    }
  ```
  * 400
  * 500

## DELETE

채팅방 삭제

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  * 400
  * 500

# /open-chatting/{crid}/chatting

## GET

채팅방에서 채팅 불러오기

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
            {
                "mid":"메세지 ID",
                "nickname":"닉네임",
                "text":"채팅 내용",
                "time":"보낸 시간",
                "read_count":"읽음 횟수"
            },
            {
                "mid":"메세지 ID",
                "nickname":"닉네임",
                "text":"채팅 내용",
                "time":"보낸 시간",
                "read_count":"읽음 횟수"
            },
            ...
        ]
    }
  ```
  * 400
  * 500

## POST

채팅 작성

* 헤더
{
    "Aurthorization":"JWT"
}
* 바디
  ```
    {
        "text":"채팅 내용",
        "time":"보낸 시간"
    }
  ```

* 결과
  * 200
  * 400
  * 500


## DELETE

채팅 삭제

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  * 400
  * 500

# /open-chatting/{crid}/chatting/count

## GET

채팅방 채팅 카운트 불러오기

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 결과
  * 200
  ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            ...
        ]
    }
  ```
  * 400
  * 500

## PUT

채팅방 채팅 카운트 수정

* 헤더
```
{
    "Aurthorization":"JWT"
}
```

* 바디
```
{
    "read_time": "읽은시간"
}
```

* 결과
  * 200
  ```
    {
        "amount": 채팅 갯수(int),
        "messages":[
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            {
                "mid":"메세지 ID",
                "read_count":"읽음 횟수"
            },
            ...
        ]
    }
  ```
  * 400
  * 500
