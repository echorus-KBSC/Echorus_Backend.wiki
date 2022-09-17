# POST
https://echorous.herokuapp.com/auth

### 회원가입
https://echorous.herokuapp.com/auth/register

**request**

```
    {
        "login_id":"dbstjd1659",
        "name":"yunsung",
        "password":"1234"
    }
```
    
    
**response**
    
    json형식 다른 경우에는 400_bad_request 
    
    ```
    "user": {
            "id": 3,
            "password": "pbkdf2_sha256$320000$2bVYYHtUE1t1SosSdAIKVN$xeSh/tDmJWhvJg+MIcPGjto33VG/m+kAI8Fkk4GXjnU=",
            "last_login": null,
            "login_id": "dbstjd1659",
            "name": "yunsung",
            "is_superuser": false,
            "is_staff": false,
            "is_active": true,
            "created_at": "2022-08-20T09:00:16.725162Z",
            "updated_at": "2022-08-20T09:00:16.725196Z",
            "groups": [],
            "user_permissions": []
        },
        "message": "register success",
        "token": {
            "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjYwOTkzMjE2LCJpYXQiOjE2NjA5ODYwMTYsImp0aSI6ImUwNzI0YmVkNDMzNjRiY2JiZDgxOGU1NDQ3MGMyMjJiIiwidXNlcl9pZCI6M30.ER2TJF1yVlEKy5OVKggtofL1lRsRL3i7zwowSOtkJIA",
            "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY2MTU5MDgxNiwiaWF0IjoxNjYwOTg2MDE2LCJqdGkiOiIxYjlkNWUzMWI4NTQ0YThmOTUyZWEzYWZkZjRkYTk5OCIsInVzZXJfaWQiOjN9.DEi0WJmumo-VWwZ4OU00ZwfU7aDu6asu0CB86fgJH9k"
        }
    }
    ```
### 로그인
https://echorous.herokuapp.com/auth/login
    
**request**
    
```
{
    "login_id":"dbstjd0924",
    "password":"1234"
}
```
    
**response**
    
```
    {
        "user": {
            "id": 1,
            "password": "pbkdf2_sha256$320000$PozrwUVG3dHoMOfFZQRGtg$MfL+glCeC7p0Y+OZvN+zUY6+fqHpPP1vrsdBXtkbOBY=",
            "last_login": null,
            "login_id": "dbstjd0924",
            "name": "장윤성",
            "is_superuser": false,
            "is_staff": false,
            "is_active": true,
            "created_at": "2022-08-18T16:40:24.424724Z",
            "updated_at": "2022-08-18T16:40:24.424724Z",
            "groups": [],
            "user_permissions": []
        },
        "message": "login success",
        "token": {
            "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjYwOTkzMzM3LCJpYXQiOjE2NjA5ODYxMzcsImp0aSI6IjUyZWI2ZTRjMWIzZjRmNDhiZmRhZDc3ZDlkNWMxYzkwIiwidXNlcl9pZCI6MX0.zdC_W0IuzUfeDWUrzZ_ifh-t-wds3e0-9h3czG_FKnw",
            "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY2MTU5MDkzNywiaWF0IjoxNjYwOTg2MTM3LCJqdGkiOiI4YzQ2MDNiNjdlOGI0MzU5OTk2ZDRkYzQ1Nzc5OWY2OCIsInVzZXJfaWQiOjF9.Yn5N6oAIaX0soIJN4TextFxhyHEuzgmkuCsB9Nymj0I"
        }
    }
```
    
## 로그아웃
    
https://echorous.herokuapp.com/auth/logout

**request**
    
```
    {
        "login_id":"dbstjd0924",
        "password":"1234"
    }
```
    
**response**
    
```
    {
        "message": "Logout success"
    }
```