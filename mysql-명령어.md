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

```
(1) DB/Table 저장 (mysqldump 명령어 사용!)
$mysqldump -uroot -p DB_NAME > DB_FILE_NAME.sql
$mysqldump -uroot -p DB_NAME TABLE_NAME > TABLE_FILE_NAME.sql

(2) DB/Table 가져오기 (mysql 명령어 사용!  --> Not mysqldump!) 
$mysql -uroot -p DB_NAME < DB_FILE_NAME.sql
$mysql -uroot -p DB_NAME < TABLE_FILE_NAME.sql   ( Table 이름은 안붙이고 DB이름만! )

```


< create 등 mysql 좋은 예제 >  
https://futurists.tistory.com/11  


< 디비 스키마(Schema)만 백업받기 >  
https://okky.kr/article/399092   
```
2.디비 스키마(Schema)만 백업받기
>>초기에 작성해 놓은 테이블 스키마가 없을때 어떻게 하겠는가? 
만약 하나의 테이블이라면 desc 해서 일일이 다 삽질을 하면 되것지만 만약 테이블이 100개라 

면 ..크억...이럴때 사용하는 mysqldump옵션이 있습니다. 
-d 입니다. 

!.edu라는 디비의 모든 테이블 스키마를 백업받으려면 

mysqldump -u mysql_admin -p -d edu > edu_db.sql 

!.edu라는 디비의 a라는 테이블 스키마를 백업받으려면 

mysqldump -u mysql_admin -p -d edu a> edu_a_table.sql
```
