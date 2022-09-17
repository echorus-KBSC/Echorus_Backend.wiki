## requirement.txt 만들기
터미널에 아래와 같은 명령어를 입력해준다.
```
pip freeze > requirement.txt
```
## Procfile 만들기
manage.py와 동일한 위치에 Procfile을 만들어서 아래의 코드를 넣어준다.
```
web: gunicorn server.wsgi --log-file -
```
### heroku에서 지원하는 python버전으로 변경하기
manage.py와 동일한 위치에 runtime.txt를 만들어서 아래의 코드를 넣어준다.
```
python-3.9.5
```
## heroku에 배포하기
```
heroku login
git add .
git commit -am 'deploy'
git push heroku master
```