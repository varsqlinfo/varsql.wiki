# 개발배경 및 목적
개발자나 DBA 가 언제 어디서나 db client 설치 없이 웹으로 손쉽게 DB에 접근 해서 작업을 할 수 있게 하고,  개발자가 반복적으로 작업하는 테이블 명세서나 코드를 손쉬게 생성할수 있게 하고 DB의 접근을 중앙에서 관리 함으로해서 DB의 보안을 높이기 위해서 개발함 

# 지원 DATABASE
* H2 
* MySQL 
* MariaDB
* Oracle 
* SQL Server 
* PostgreSQL 
* CUBRID 
* Tibero

# 지원 브라우저

* Chrome
* Internet-explorer 10+
* Firefox
* Opera

# 실행전 확인 사항
* java 1.8 이상 설치 확인 
* JAVA_HOME 확인

# 실행방법
1. [실행파일 다운로드](https://github.com/varsqlinfo/varsql/releases/latest)에서 varsql-[최선버전].zip파일 다운로드 

2. 압축 풀기.

3. bin/ 폴더 밑에 -startup.bat 또는 startup.sh 실행

4. 브라우저에서 http://localhost:12312/vsql

5. 초기 관리자 id/pw id : varsqladmin pw : varsqladmin


# 실행시 문제 해결 방법. 
실행 : 
window : [압축해제경로]/bin/startup.bat
linus : [압축해제경로]/bin/startup.sh

1. JRE_HOME 이 시스템 변수에 등록되어있지 않을경우 발생.
 로그 
    The JRE_HOME environment variable is not defined correctly
    This environment variable is needed to run this program
 조치
    내컴퓨터-> 마우스 오른쪽후 속성 클릭 -> 고급 시스템 설정 -> 환경변수 클릭
    새로만들기 클릭후 
    변수 이름 : JRE_HOME
    변수값 : ["java설치 경로 추가 후 확인"] ex)C:\Java\zulu\jre
    
-- JRE_HOME
![jre_home](https://user-images.githubusercontent.com/46696460/63925077-6b86c900-ca84-11e9-8d98-b845d7a044c1.PNG)

-- JAVA_HOME
![java_home](https://user-images.githubusercontent.com/46696460/63925076-6b86c900-ca84-11e9-873f-db4c3d9a1ce4.PNG)


