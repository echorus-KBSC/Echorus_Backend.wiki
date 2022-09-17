# **GET**

## card

[https://echorous.herokuapp.com/card](https://echorous.herokuapp.com/card)
### 전체 카드
```  
    https://echorous.herokuapp.com/card
    
    [
        {
            "id": 1,
            "image": "/echorous.herokuapp.com/card/image/1.jpg",
            "title": "방치된 쓰레기",
            "category": 4,
            "style": 0,
            "description": "거리와 공공시설에 방치된 쓰레기가 증가하여 지속적인 토양오염도 및 생물 위험도가 상승합니다",
            "soil": -2,
            "air": 0,
            "radio": 0,
            "trash": -4,
            "ocean": -1,
            "approval": -2,
            "capital": 0,
            "product": 0
        },
        {
            "id": 2,
            "image": "/echorous.herokuapp.com/card/image/2.jpg",
            "title": "태평양 거대 쓰레기 지대",
            "category": 4,
            "style": 0,
            "description": "해양생물(고래, 생선) 멸종 및 개체 수 감소, 해양오염이 증가합니다",
            "soil": 0,
            "air": 0,
            "radio": 0,
            "trash": -2,
            "ocean": -4,
            "approval": -2,
            "capital": 0,
            "product": 0
        }
    ]
```
### 카테고리별 카드 
```
    
    ['일반' : 0,'대기' : 1,'토양': 2,'해양' : 3,'쓰레기' : 4,'우주' : 5,'방사능' : 6]
    
    https://echorous.herokuapp.com/card/{category}
    
    [
        {
            "id": 88,
            "image": "/echorous.herokuapp.com/card/image/88.jpg",
            "title": "기온 역전",
            "category": 1,
            "style": 0,
            "description": "매연으로 인해 지면에 가까운 차가운 공기가 순환하기 않고 계속 바닥에 잠기게 됩니다",
            "soil": 0,
            "air": -3,
            "radio": 0,
            "trash": 0,
            "ocean": 0,
            "approval": 0,
            "capital": 0,
            "product": 0
        },
        {
            "id": 89,
            "image": "/echorous.herokuapp.com/card/image/89.jpg",
            "title": "스모그 사태",
            "category": 1,
            "style": 0,
            "description": "기온 역전 현상이 심화되어 스모그 사태가 발생합니다, 일부의 시민들이 극심한 고통을 호소합니다",
            "soil": 0,
            "air": -7,
            "radio": 0,
            "trash": 0,
            "ocean": 0,
            "approval": -3,
            "capital": 0,
            "product": 0
        }
    ]
 ```
### keyword별 카드
```    
    https://echorous.herokuapp.com/card/search?word=””&opt=””
    
    opt : [0:제목,1:내용,2:둘다]
    
    word없으면 오류남
    
    // url : https://echorous.herokuapp.com/card/search?word=오염&opt=0
    [
        {
            "id": 94,
            "image": "/echorous.herokuapp.com/card/image/94.jpg",
            "title": "오존 오염",
            "category": 1,
            "style": 0,
            "description": "쓰레기 소각장, 탄소 연소, 화학산업 단지의 지속적인 사용으로 오존이 오염됩니다",
            "soil": 0,
            "air": -5,
            "radio": 0,
            "trash": 0,
            "ocean": 0,
            "approval": 0,
            "capital": 0,
            "product": 0
        },
        {
            "id": 95,
            "image": "/echorous.herokuapp.com/card/image/95.jpg",
            "title": "대기오염의 경각심",
            "category": 1,
            "style": 0,
            "description": "WHO의 추정에 따르면 매년 420,0000명이 대기오염으로 사망하고 있다는 사실을 알려 시민들의 경각심을 돋굽니다",
            "soil": 0,
            "air": 0,
            "radio": 0,
            "trash": 0,
            "ocean": 0,
            "approval": 4,
            "capital": 0,
            "product": 0
        }
    ]
 ```   