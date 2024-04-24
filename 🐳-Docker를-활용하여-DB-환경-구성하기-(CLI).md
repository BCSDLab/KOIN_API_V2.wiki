오직 명령어로만 구성되어있습니다.

GUI 통한 작업을 원한다면 [🐳 Docker를 활용하여 DB 환경 구성하기 (GUI)](https://github.com/BCSDLab/KOIN_API_V2/wiki/%F0%9F%90%B3-Docker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-DB-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0-(GUI)) 문서를 참고해주세요

## MySQL

```shell
docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=qwer1234 -e MYSQL_DATABASE=koin --name mysql_container mysql
```
이때 설정되는 정보는 다음과 같습니다.

> **username: root**
> 
> **password: qwer1234**

본인의 값에 맞게 MYSQL_ROOT_PASSWORD 값을 수정하면 됩니다.

## Redis

```shell
docker run -d -p 6379:6379 --name redis_container redis
```

## Mongo

```shell
docker run -d -p 27017:27017 --name mongo_container mongo
```

# 결과

```shell
docker ps
```

<img width="1103" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/f38027c5-d5e9-4181-abbe-1e9495485cbf">
