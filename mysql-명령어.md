< Mysql 기본 명령어 >

http://kwon37xi.egloos.com/1634694  

* 설명 매우 좋음  
https://mrrootable.tistory.com/29  
[예제 내용]  
```
$service mysql start
$mysql

$mysql -u root -p
$mysql -u root -p 192.168.0.3

mysql>show databases;
mysql>use mysql;
mysql>create table members(
 -> memberid char(4) primary key,
 -> password varchar(10) not null,
 -> membername varchar(20) not null,
 -> phone_number varchar(11));

mysql>show tables;
mysql>describe members;
mysql>insert into members(memberid, password, membername) values('mrrootable', '1234', 'Mr.Rootable');

mysql>select memberid, membername, password from members;

$mysqldump --tab=/tmp --user root -p mysql members;
$ls  
 --> ~~~~~~ members.sql
 --> ~~~~~~ members.txt
mysql>cat members.txt
mrro  1234  Mr.Rootable   \N
```




< mysqldump - DB및 테이블 저장/가져오기 >  
https://bozeury.tistory.com/entry/mysql-%EC%BD%98%EC%86%94%EC%97%90%EC%84%9C-sql-%ED%8C%8C%EC%9D%BC-%EB%82%B4%EB%B3%B4%EB%82%B4%EA%B8%B0   

< create 등 mysql 좋은 예제 >  
https://futurists.tistory.com/11  