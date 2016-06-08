### npm forever
실제로 서비스를 운영하려면 서버는 항상 실행되고 있어야 사용자의 요청을 처리할 수 있다. 
평소 하던 것 처럼 node app.js 로 실행했다가는 ctrl+c 하면 종료되버린다. 
forever를 사용하면 우리가 원하는 일을 간단히 할 수 있게 도와준다. 

https://www.npmjs.com/package/forever

````
npm install forever -g 
`````
위의 명령어로 다운받기 

* 서버를 deamon으로 실행 : forever start [script file이름]    
ex ) forever start app.js

* forever로 실행중인 process list보기 : forever list

* deamon서버를 끄기 : forever stop  [script file이름]    
ex ) forever stop app.js

#### 이외에도 많은 옵션들이 위의 링크에 가면 안내되어있음. 
#### 단, 얼마나 안정적인 library인지는 확인하지 못했음. 엄청나게 많은 유저가 사용하는 서비스에서 써도 괜찮을까?!!?

