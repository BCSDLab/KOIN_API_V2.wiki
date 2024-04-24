편리하게 Docker Desktop GUI를 활용하면서 설명을 이어나가겠습니다.
CLI가 편하신 분들은 CLI로 환경 구성 페이지를 확인해주세요

> 검색하는 창의 위치
> 
> <img width="1432" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/12653c3e-b2be-4917-9cc9-66866f0c241d">

이미지 검색창에서 mysql을 검색하고 Run을 누릅니다.

## MySQL

<img width="557" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/91afc485-fe5f-455e-a08e-ff5862cfc0bf">

위와 같은 창이 뜨면 `Container name`, `Host port`에 위 사진처럼 정보를 작성해줍니다.

MySQL같은 경우는 root password를 설정해줘야하기 때문에 environment 쪽에 `MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD` 속성을 작성해줘야합니다.

위 사진대로 설정한다면 설정되는 정보는 다음과 같습니다.
> **username: root**
> 
> **password: qwer1234**

본인의 값에 맞게 MYSQL_ROOT_PASSWORD 값을 수정하면 됩니다.

`MYSQL_DATABASE`는 `koin`을
`MYSQL_ROOT_PASSWORD`에는 본인이 설정할 비밀번호를 작성해주시면 됩니다.


작성 후 하단의 Run을 눌러주면 구동됩니다.

Redis, MongoDB도 위 과정을 동일하게 따라하며 Run 합니다.

## Redis

<img width="801" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/2bdeab14-3a8f-4888-bd43-8474def92a9a">

<img width="555" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/31d3e404-4d43-4a40-ac45-12ca26c711a5">

## Mongo

<img width="816" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/fc007789-7fc9-4604-bc75-15d8e7913eec">

<img width="560" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/ff3008f2-4996-412b-98d4-19f55875fa04">

# 결과

<img width="1438" alt="image" src="https://github.com/BCSDLab/KOIN_API_V2/assets/49794401/5b39e074-8673-4bc3-8044-e85b79c11d17">
