이것은 ubuntu 14.04 기준이다. 특별히 digitalocean의 서버를 이용하기도 했다.(그래서 튜토리얼이...)
방법은 크게 두 가지 이다. 

#### nodejs만으로 서버를 구성 할 것이라면, 

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server

이것을 착실히 따라한다. root로 웬만하면 서버를 운영하지 말자.
#### server를 구성한 뒤 해야할 일을 따라하자. ++ 이 링크에 없지만, ubuntu에 한글을 설치해주자!!!(ubuntu 한글 설치) 로 검색

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04

* 단, root가 아닌 user는 80포트를 쓸 권한이 없다. 따로 명령어를 실행해 설정해주거나, ip table을 이용하는 수법(?)을 써야함. 

==============
#### 나는 아예 nginx를 쓸거야!!!

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04

pm2 (정확히 알아보지 않았지만, app 실행/ monitoring 하는 manager같은 프로그램) 여러개의 app을 한 서버에서 관리할 것이라면
필요할 것 같다. 혹은 실제 서비스 운영할 거라면 편리할 것으로 추측.  
nginx 실서비스를 할 생각이라면 꼭 필요할 것이다... 최소 점검페이지는 띄워야 하기 때문!

#### server를 구성한 뒤 해야할 일을 따라하자.는 위에랑 똑같이 해도 될 것이다. 