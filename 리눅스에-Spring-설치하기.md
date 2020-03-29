(1. vscode 설치)  
2. java 설치  
3. maven 설치  
4. tomcat 설치  
5. vscode 플러그인 설치  
6. tomcat, maven, junit등과 연동 확인  

#  2. java 설치
- sudo apt-get install openjdk-8-jdk
- vi /etc/profile
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=$CLASSPATH:$JAVA_HOME/jre/lib/ext:$JAVA_HOME/lib/tools.jar
```
- source /etc/profile
- echo $JAVA_HOME으로 확인
- java -version
 
# 3. maven 설치
- sudo apt-get install vim
```
export MVN_HOME=/usr/share/maven
export PATH=$PATH:$MVN_HOME/bin
```
- source /etc/profile
- mvn -version

# 4. tomcat 설치
- http://tomcat.apache.org/ 이동
- download tab에서 tomcat8 tar.gz파일 설치
- tar -xvzf 파일이름
- /usr/local로 이동
- tomcat 폴더 내부의 bin/startup.sh 실행
- localhost:8080으로 동작 확인

# 5. vscode 플러그인 설치


*참고  
https://velog.io/@shson/vscode-spring%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0-g6k6d88co6
