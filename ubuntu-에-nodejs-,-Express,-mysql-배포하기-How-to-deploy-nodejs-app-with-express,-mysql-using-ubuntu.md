#### To do list

##### ubuntu가 설치된 서버를 마련한다. (서버를 받을 때 ubuntu도 안깔려있다면, 그것도 설치해야함.)
digitalocean을 사용했다. heroku , aws 등에서 서버를 마련할 수 있음. 

##### 받은 서버 ip주소, 비밀번호, 사용자 아이디로 서버에 접속한다. 
````
ssh 사용자아이디@ip주소 ex) ssh root@128.01.102.22
````
이렇게 입력하면 비밀번호를 입력하라고 할 것임.

##### root user로 작업할 생각을 하지말고, adduser로 root만큼의 권한이 있는 사용자를 만들자!
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04    
http://thinkpro.tistory.com/16

위 링크를 참조하면 쉽게 만들 수 있음. 내가 실행했던 명령어들은 아래와 같음. 
````
adduser demo
gpasswd -a demo sudo
sudo vi /etc/sudoers 

[demo] ALL=(ALL:ALL) ALL (root처럼 권한을 줌) 
````

##### ubuntu에 한글을 설치해주자.
[ubuntu에 한글 설정](https://github.com/outofmap/weddingCard/wiki/Nodejs-ubuntu-14.04%EC%97%90-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-with-DigitalOcean)

##### mysql을 설치하자!
아래 링크를 참조하면서 착실하게 따라했고, 한 번에 mysql 5.7을 설치했다. 
(mysql 5.6을 두 번이나 설치/삭제를 반복해도 설치 직후 mysql -uroot -p 로 실행불가능한 버그가 반복되어서 5.7로 설치하니 한번에 성공!)
https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04    
혹시라도 mysql 설치에 실패해서 삭제해야한다면, 남김없이 모조리 지워야 이후 설치하는 것이 정상동작한다.
http://askubuntu.com/questions/172514/how-do-i-uninstall-mysql   
이 링크를 참조해서 mysql* 로 관련된 모든 파일을 다 삭제해야함...

##### mysql에 utf8 을 세팅하자!!!!
[mysql 한글 설정](https://github.com/outofmap/weddingCard/wiki/Nodejs-ubuntu-14.04%EC%97%90-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-with-DigitalOcean)

##### nodejs를 설치하자!
나의 경우 아래 명령어로 설치가 끝났다. 
````
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install npm
````
단, nginx로 구성하고 싶다면 [nodejs nginx ubuntu에 설치](https://github.com/outofmap/weddingCard/wiki/ubuntu-14.04-%EC%97%90-nodejs-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0) 위키를 참조하자.

##### git에 nodejs로 만든 app이 있다면 git clone하자!
````
git clone [나의 git respository url]
````

##### package.json을 확인하자. 배포에 필요한 library들이 package.json에서 빠진 것은 없는지?!!
없다면
````
npm install
````
명령어를 프로젝트의 root directory에서 root directory에 package.json이 존재하는 상태일 때 입력한다.
그러면 package.json에 있는 library들을 알아서 install해준다 !! (yeah~!!) 
* 프로젝트의 root directory?? git clone해서 생겨난 directory 이름이 nodeproject라면 여기가 프로젝트의 root directory이다.
이 디렉토리에 package.json이 있다면 여기에서 npm install하면 된당!! 그래도 모르겠으면, pwd 를 입력해보자 지금 있는곳의 path를 알려줌. 

##### mysql의 db와 table을 local과 동일하게 해주자. 
* sql 파일을 실행해서 local과 동일한 database와 table을 셋팅하는 법 
잠깐, 지금 uft8 설정을 마치지 않았다면 그것부터 하라. 그렇지 않으면 한글데이터를 넣더라도 모조리 깨질것이고,처음부터 다시해야할 것이다. 

sql파일이 있는 곳에서 pwd로 경로를 확인, 복사해두자. 
mysql에 접속한다. (mysql -u사용자 -p)
````
source [파일경로/파일명]
ex) source /home/demo/start.sql
````
위의 명령어를 mysql console에서 입력하면 끝! 
잘 생성됐는지 확인하기 위해 use db, select * from table 등을 해보자. 

##### nodejs script파일에서 port설정
port를 개발용으로 80을 쓰고있지않았을 것이다. 3000,7000,8000 등을 썼다면,실제 배포에서는 80으로 바꾸고 싶을 것이다. 
만약 안 바꿔도 되면 port 80으로 바꾸기를 하지 않아도 된다. 
[nodejs 80 port](https://github.com/outofmap/weddingCard/wiki/Nodejs-ubuntu-14.04%EC%97%90-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-with-DigitalOcean) 나의 삽질기록을 참조해 80으로 바꿔주자. 
단, nginx를 택했다면 이 과정을 하지 않고 nginx설정을 하면 될 것이다. (아마도...)

##### mysql 접속정보 수정
mysql 접속에 필요한 정보들을 server에서 설치한 mysql에 맞게 변경해준다. 
* 혹시라도 table이 의도와 다르게 생성되었거나, table과 넣고 빼는 data 형식에 문제가 있는 경우 err도 찍히지 않는데 
mysql sql은 실행되지 않는 bug를 경험하게 된다. 서버에서만 mysql관련 기능이 안된다면? local와 remote세팅이 똑같은지 확인해주자!

##### node app.js 명령어로 실행해보기
test 삼아 실행해보고, ip주소:port번호 를 브라우저에 입력해서 local처럼 잘되는지 확인하자!

##### 영원히(?) 배포하고 싶다면 forever를 쓰자
forever를 사용하면 deamon으로 배포할 수 있게 해준다. start, 상태확인, stop이 너무쉽다!
````
npm install forever -g        //이렇게 설치
forever list                   //forever로 실행한 ps확인
forever start app.js          //script deamon으로 실행
forever stop app.js           //forever로 실핸한 ps 종료
````

##### 수정사항이 생기면 어쩌지?
local 혹은 remote에서만 수정하고 한쪽만 git을 최신상태로 맞춰놓는 것이 편하다. 
왔다갔다하면서 수정했다면 작업 전에 git pull을 해서 최신변경 상태로 맞추고 계속 작업해야하고
db 정보등이 계속 달라져서 바꿔줘야한다.

##### 다음에는 DB정보는 따로관리해보자 ㅜㅜ


