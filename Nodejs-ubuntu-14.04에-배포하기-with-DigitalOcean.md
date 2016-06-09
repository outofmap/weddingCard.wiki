### 삽질기록

##### mysql 5.5와 5.6이 설치 후 실행할 수 없는 error발생 (1,2시간 걸림 ㅠㅠ)
* 해결 : 깨끗이 삭제 후 mysql 5.7 설치하니 모든 문제가 해결되었다.  
참조 링크 https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04

##### linux ubuntu 한글 깨짐 문제 발생
* 해결 : ubuntu 14.04 한글 깨짐 으로 검색 해서 해결. 앞으로는 ubuntu 서버 세팅 작업에 포함시킬 일! 
http://theoretical.tistory.com/entry/%EC%9A%B0%EB%B6%84%ED%88%AC-%ED%84%B0%EB%AF%B8%EB%84%90%EC%97%90%EC%84%9C-%ED%95%9C%EA%B8%80-%EA%B9%A8%EC%A7%90-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0
http://cirrus.tistory.com/46

##### mysql 한글 설정 및 권한 설정 부여 
* 해결 : 한글 설정은 검색해서 해결했고, 권한 설정도 검색해서 따라함. 
http://link2me.tistory.com/431

##### app을 실행하니 mysql 연결에 문제가 없는데, db에서 select/ insert가 안되었다. 
* 해결 : 
  1) 처음에는 connection 이 실패했다고 생각했는데 if(err) console.log(err); 를 해봐도 찍히지 않아서, 
error상황이 아닌건지 뭔지 감을 잡을 수 없었음.    
  2) select가 되는지 확인하지 위해 수동으로 insert 해서 한 개 post만 넣어보기로 함.    
  3) insert query를 실행하는데 실패함, id auto_increment 설정 안되어있고, timestamp default 설정도 안되었음.     
  4) 위의 두개 설정을 수정하기 위해 table drop후 local에 있는 show create table table.name 으로 post table제대로 생성.    
  5) 한글 데이터를 입력하는데 아예 terminal에서 한글 타이핑 안되는 문제 발견. 이제서야 linux ubuntu 한글 설정을 따로 해줘야하는 것을 깨달음.    
  6) 한글 설정을 마치고, insert 쿼리 한글데이터와 함께 성공.     
  7) 이 모든 것을 하니 select로 알아서 data 잘 가져오고 insert도 app에서 잘 되었다.    
최종적으로는 table이 제대로 생성되지 않은 것이 문제였다고 판단, ubuntu한글 문제도 발견해서 다행이었음.     


##### nodejs 80 port로 실행할 수 없는 문제 발생   
* 해결 : nodejs는 원래 root만 80 port로 실행할 수 있게 하고 있다. 그래서 아래의 명령어를 입력해주면 root가 아닌 user도 
80port로 실행할 수 있게 된다. (이런 이유로 'nodejs prodution install guide by. digitalOcean' 은 nginx를 등장시켰나보다...80port도 못쓰는 상황에서는 nginx를 쓰는 것이 더 나으니까!!)    
나는 여러 app을 실행할 것도 아니고 확장할 계획도 없어서 nginx를 오버 엔지니어링이라고 생각해 nodejs만 설치해서 local과 같은 환경으로 구성하는 편을 택했다.  
````
sudo apt-get install libcap2-bin
sudo setcap cap_net_bind_service=+ep /usr/local/bin/node
````
참조 : http://stackoverflow.com/questions/6109089/how-do-i-run-node-js-on-port-80     
https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps

##### 두둥,그러나 두번째 명령어가 failed였고, /user/local/bin/node에 문제가 있다는 에러였다. 
* 해결 : stackoverflow에서 나와 같은 증상의 사람을 발견, 참고했다. 
두번째 명령어를  /usr/bin/nodejs 로 수정해서 시도했더니 드디어 가능했다!!!
http://serverfault.com/questions/665709/allowing-node-js-applications-to-run-on-port-80