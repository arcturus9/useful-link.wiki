* PostgreSQL, SELECT 구문 총정리  
https://modesty101.tistory.com/274   
'''
--CREATE TABLE Address
--(name       VARCHAR(32) NOT NULL,
 --phone_nbr  VARCHAR(32) ,
 --address    VARCHAR(32) NOT NULL,
 --sex        CHAR(4) NOT NULL,
 --age        INTEGER NOT NULL,
 --PRIMARY KEY (name));
--INSERT INTO Address VALUES('인성',   '080-3333-XXXX', '서울시',   '남', 30);
--INSERT INTO Address VALUES('하진',   '090-0000-XXXX', '서울시',   '여', 21);
--INSERT INTO Address VALUES('준',     '090-2984-XXXX', '서울시',   '남', 45);
--INSERT INTO Address VALUES('민',     '080-3333-XXXX', '부산시',   '남', 32);
--INSERT INTO Address VALUES('하린',   NULL,           '부산시',   '여', 55);
--INSERT INTO Address VALUES('빛나래', '080-5848-XXXX', '인천시',   '여', 19);
--INSERT INTO Address VALUES('인아',   NULL,           '인천시',   '여', 20);
--INSERT INTO Address VALUES('아린',   '090-1922-XXXX', '속초시',   '여', 25);
--INSERT INTO Address VALUES('기주',   '090-0001-XXXX', '서귀포시', '남', 32);
--select * from address;
--

--SELECT name, address  FROM Address WHERE address = '인천시';
--select name, age from address where age >= 30;
--select name, address, age from address where address = '서울시' and age >= 30;
--select name, address, age from address where address = '서울시' OR age >= 30;
--select name, address, age from address where address = '서울시' or address = '부산시' or address = '인천시';
--select name, address from address where address in ('서울시', '부산시', '인천시');
--select name, phone_nbr from address where phone_nbr is not null;
--select sex, count(*) from address group by sex;
--select address, count(*) from address group by address;
--select count(*) from address group by ();
--select count(*) from address;
--select address, count(*) from address group by address having count(*) = 1;
--select name, phone_nbr, address, sex, age from address order by age DESC;
--create view CountAddress(V_address, cnt)
--select address, count(*) from address group by address;
--create view CountAddress(V_address, cnt) as select address, count(*) from address group by address;
--select v_address, cnt from countAddress;

--CREATE TABLE Address2
-- (name       VARCHAR(32) NOT NULL,
-- phone_nbr  VARCHAR(32) ,
-- address    VARCHAR(32) NOT NULL,
-- sex        CHAR(4) NOT NULL,
-- age        INTEGER NOT NULL,
--PRIMARY KEY (name));
--INSERT INTO Address2 VALUES('인성', '080-3333-XXXX', '서울시', '남', 30);
--INSERT INTO Address2 VALUES('민',   '080-3333-XXXX', '부산시', '남', 32);
--INSERT INTO Address2 VALUES('준서', NULL,            '부산시', '남', 18);
--INSERT INTO Address2 VALUES('지연', '080-2367-XXXX', '인천시', '여', 19);
--INSERT INTO Address2 VALUES('서준', NULL,            '인천시', '여', 20);
--INSERT INTO Address2 VALUES('중진', '090-0205-XXXX', '속초시', '남', 25);

--select name from address where name in (select name from address2);
--select * from address union select * from address2;
--select * from address intersect select * from address2;

select * from address except select * from address2;
'''