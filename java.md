 * install
  - sudo add-apt-repository ppa:webupd8team/java
  - sudo apt-get update
  - sudo apt-get install oracle-java8-installer
  - sudo apt-get install oracle-java8-set-default




* javax.net.ssl.SSLProtocolException: handshake alert: unrecognized_name problem

- 자바 실행 옵션에  -Djsse.enableSNIExtension=false 추가하면 된다.