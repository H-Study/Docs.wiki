Naver Cloud Platform 에서 무료 장비 받아서 구축했습니다.
스터디용으로는 충분할 것 같아요.

접속정보는 메신저 ㄱㄱ

DB는 PostgreSQL 인데 혹시 다른 DB 를 사용하고 싶다! 하면 말씀 주십시오.

---

PostgreSQL 셋팅 과정

## postgresql 설치 경로

* DB DATA DIR :
/var/lib/pgsql/9.4/data

* DB CONF : 
/var/lib/pgsql/9.4/data/postgresql.conf
/var/lib/pgsql/9.4/data/pg_hba.conf

* DB LOGDIR :
/var/lib/pgsql/9.4/data/pg_log

> ps -ef | grep pgsql
postgres   653     1  0 16:51 ?        00:00:00 /usr/pgsql-9.4/bin/postgres -D /var/lib/pgsql/9.4/data

## postgresql 권한 및 db 생성
psql 하면 계정이 없다고 나온다. 기본계정인 postgres 로 계정 바꿔서 들어가본다
> sudo -u postgres -i
> psql

> SELECT datname FROM pg_database;

계정 및 DB 생성 (admin / admin1234 으로 하는 경우)
> CREATE USER admin WITH PASSWORD 'admin1234';
> CREATE DATABASE admin_db;
권한 부여
> GRANT ALL PRIVILEGES ON DATABASE admin_db to admin;
> \q; (종료)

* 참고 문서 : http://postgresguide.com/setup/users.html

## port open
/var/lib/pgsql/9.4/data/postgresql.conf 설정에서 listen_addresses 추가
모든 address 를 허용하므로 "*" 을 추가한다
> listen_addresses 에 "localhost, *" 으로 넣으니 안됨. 이유는 모르나 "*" 만 넣으니 잘됨

