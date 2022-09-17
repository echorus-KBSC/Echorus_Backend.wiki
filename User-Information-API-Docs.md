# GET
### user

https://echorous.herokuapp.com/user

### 유저 전체 상황
http://echorous.herokuapp.com/user/search
```  
    [
        {
            "id": 1,
            "username": "윤성",
            "soil": 50,
            "air": 50,
            "radio": 50,
            "trash": 50,
            "ocean": 50,
            "approval": 50,
            "capital": 50,
            "product": 50,
            "year": 50,
            "success": 0
        }
    ]
```
    
### 세부 유저 상황
http://echorous.herokuapp.com/user/search/{username}
```  
    {
        "User": {
            "id": 1,
            "username": "윤성",
            "soil": 50,
            "air": 50,
            "radio": 50,
            "trash": 50,
            "ocean": 50,
            "approval": 50,
            "capital": 50,
            "product": 50,
            "year": 50,
            "success": 0
        },
        "AchievementArray": [
            {
                "title": "올라운더",
                "description": "모든 분야 오염도 15% 미만 달성",
                "success": 1
            },
            {
                "title": "미래지향적 국가",
                "description": "모든 분야 오염도 25%미만 달성 & 지지도 80이상 달성",
                "success": 1
            }
        ]
    }
```

# POST
### 유저 현재 상태 저장   
https://echorous.herokuapp.com/user/save    
**request**    
```
    {
        "username":"윤성",
        "soil":50,
        "air":50,
        "radio":50,
        "trash":50,
        "ocean":50,
        "approval":50,
        "capital":50,
        "product":50,
        "year":50,
        "success":0
    }
    
```
**response**
    
이미 저장을 한 상태에서는 update된다.
    
데이터가 올바른 형식으로 들어가지 않은 경우에 error code 400(bad request) 발생
    
```
    // 올바르게 들어갔을 경우
    {
        "username":"윤성",
        "soil":50,
        "air":50,
        "radio":50,
        "trash":50,
        "ocean":50,
        "approval":50,
        "capital":50,
        "product":50,
        "year":50,
        "success":0
    }
```
### 유저 현재 업적 상태 저장
    
https://echorous.herokuapp.com/user/achievement
    
**request**
    
```
    {
        "username":"윤성",
        "user_id":0, // user_id는 아무값이나 넣어주면 된다
        "achievement_id":3
    }
```
    
**response**
    
username이 없는 경우에는 404 not found를 내보낸다.
    
업적이 저장되지 않은 경우에는 400 bad request를 내보낸다.
```
    {
      "id":1
      "user_id":1, // username의 id를 저장해놓는다.
      "achievement_id":3
    }
```
