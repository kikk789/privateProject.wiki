--------------------------------------------------------
--  파일이 생성됨 - 화요일-2월-28-2023   
--------------------------------------------------------
--------------------------------------------------------
--  DDL for Table BOARD
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."BOARD" 
   (	"BOARD_ID" NUMBER, 
	"BOARD_TITLE" VARCHAR2(500 BYTE), 
	"BOARD_CONTENT" VARCHAR2(500 BYTE), 
	"BOARD_REG_DATE" DATE, 
	"BOARD_UP_DATE" DATE, 
	"BOARD_URL" VARCHAR2(500 BYTE), 
	"MEM_ID" VARCHAR2(50 BYTE), 
	"HIT" NUMBER, 
	"THUMBNAIL" VARCHAR2(500 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table CAL
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."CAL" 
   (	"WEEK" VARCHAR2(1 BYTE), 
	"DAY" VARCHAR2(4 BYTE), 
	"NUM_DAY" VARCHAR2(2 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table DEPARTMENT
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."DEPARTMENT" 
   (	"DEPTNO" NUMBER(3,0), 
	"DNAME" VARCHAR2(25 BYTE), 
	"PART" NUMBER(3,0), 
	"BUILD" VARCHAR2(20 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" ;
--------------------------------------------------------
--  DDL for Table DEPT2
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."DEPT2" 
   (	"DCODE" VARCHAR2(6 BYTE), 
	"DNAME" VARCHAR2(20 BYTE), 
	"PDEPT" VARCHAR2(6 BYTE), 
	"AREA" VARCHAR2(16 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table EMP2
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."EMP2" 
   (	"EMPNO" NUMBER, 
	"NAME" VARCHAR2(15 BYTE), 
	"BIRTHDAY" DATE, 
	"DEPTNO" VARCHAR2(12 BYTE), 
	"EMP_TYPE" VARCHAR2(16 BYTE), 
	"TEL" VARCHAR2(20 BYTE), 
	"HOBBY" VARCHAR2(30 BYTE), 
	"PAY" NUMBER, 
	"POSITION" VARCHAR2(16 BYTE), 
	"PEMPNO" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table EXAM_01
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."EXAM_01" 
   (	"STUDNO" NUMBER, 
	"TOTAL" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table GIFT
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."GIFT" 
   (	"GNO" NUMBER, 
	"GNAME" VARCHAR2(20 BYTE), 
	"G_START" NUMBER, 
	"G_END" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table GOGAK
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."GOGAK" 
   (	"GNO" NUMBER(8,0), 
	"GNAME" VARCHAR2(12 BYTE), 
	"JUMIN" CHAR(13 BYTE), 
	"POINT" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table HAKJUM
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."HAKJUM" 
   (	"GRADE" CHAR(3 BYTE), 
	"MIN_POINT" NUMBER, 
	"MAX_POINT" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table IMAGE
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."IMAGE" 
   (	"IMG_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0), 
	"IMG_NAME" VARCHAR2(1000 BYTE), 
	"IMG_PATH" VARCHAR2(4000 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table MEMBER
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."MEMBER" 
   (	"MEM_ID" VARCHAR2(50 BYTE), 
	"MEM_NAME" VARCHAR2(20 BYTE), 
	"PASSWORD" VARCHAR2(100 BYTE), 
	"AUTH" VARCHAR2(20 BYTE), 
	"REGIST_DATE" DATE, 
	"UPDATE_DATE" DATE, 
	"REGIST_ID" VARCHAR2(50 BYTE), 
	"UPDATE_ID" VARCHAR2(50 BYTE), 
	"REGIST_IP" VARCHAR2(50 BYTE), 
	"UPDATE_IP" VARCHAR2(50 BYTE), 
	"EMAIL" VARCHAR2(50 BYTE), 
	"MEM_IMG" VARCHAR2(100 BYTE), 
	"MEM_SEX" VARCHAR2(20 BYTE), 
	"WANTTOSAY" VARCHAR2(500 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table P_GRADE
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."P_GRADE" 
   (	"POSITION" VARCHAR2(10 BYTE), 
	"S_AGE" NUMBER, 
	"E_AGE" NUMBER, 
	"S_YEAR" NUMBER, 
	"E_YEAR" NUMBER, 
	"S_PAY" NUMBER, 
	"E_PAY" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table PROFESSOR
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."PROFESSOR" 
   (	"PROFNO" NUMBER(4,0), 
	"NAME" VARCHAR2(10 BYTE), 
	"ID" VARCHAR2(15 BYTE), 
	"POSITION" VARCHAR2(15 BYTE), 
	"PAY" NUMBER(3,0), 
	"HIREDATE" DATE, 
	"BONUS" NUMBER(4,0), 
	"DEPTNO" NUMBER(3,0), 
	"EMAIL" VARCHAR2(50 BYTE), 
	"HPAGE" VARCHAR2(50 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" ;
--------------------------------------------------------
--  DDL for Table REPLY
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."REPLY" 
   (	"REPLY_ID" NUMBER, 
	"REPLY_CONTENT" VARCHAR2(500 BYTE), 
	"REPLY_GROUP" NUMBER, 
	"REPLY_DEPTH" NUMBER, 
	"REPLY_PARENT" NUMBER, 
	"REPLY_ORDER" NUMBER, 
	"REPLY_DATE" DATE, 
	"REPLY_UPDATE" DATE, 
	"MEM_ID" VARCHAR2(30 BYTE), 
	"BOARD_ID" NUMBER
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table STUDENT
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."STUDENT" 
   (	"STUDNO" NUMBER(4,0), 
	"NAME" VARCHAR2(10 BYTE), 
	"ID" VARCHAR2(20 BYTE), 
	"GRADE" NUMBER, 
	"JUMIN" CHAR(13 BYTE), 
	"BIRTHDAY" DATE, 
	"TEL" VARCHAR2(15 BYTE), 
	"HEIGHT" NUMBER(4,0), 
	"WEIGHT" NUMBER(3,0), 
	"DEPTNO1" NUMBER(3,0), 
	"DEPTNO2" NUMBER(3,0), 
	"PROFNO" NUMBER(4,0)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" ;
--------------------------------------------------------
--  DDL for Table USER_INFO
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO" 
   (	"USER_IDX" NUMBER(11,0), 
	"USER_REGISTER_DATE" DATE DEFAULT sysdate, 
	"USER_NAME" VARCHAR2(200 BYTE), 
	"USER_SOCIAL_SECUNUM" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_SEX" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_COMP" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_COMP_ENTERDATE" DATE DEFAULT NULL, 
	"USER_DEPT" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_SPOT" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_ARMY_SERV" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_MARITAL_STATUS" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_ARMY_SERV_ENTER" DATE DEFAULT NULL, 
	"USER_ARMY_SERV_LEAVE" DATE DEFAULT NULL, 
	"USER_ARMY_SERV_PERIOD" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_TELNUM_WIRED" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_TELNUM_WIRELESS" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_EMAIL" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_ZIPCODE" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_ADDRESS" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"USER_BLOODTYPE" VARCHAR2(10 BYTE), 
	"USER_WEIGHT" NUMBER, 
	"USER_LEFTSIGHT" VARCHAR2(10 BYTE), 
	"USER_RIGHTSIGHT" VARCHAR2(10 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_CAREER
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_CAREER" 
   (	"CAREER_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0), 
	"CAREER_COMP_NAME" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"CAREER_ENTERDATE" DATE DEFAULT NULL, 
	"CAREER_LEAVEDATE" DATE DEFAULT NULL, 
	"CAREER_SPOT" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"CAREER_RESPONSIB" VARCHAR2(200 BYTE) DEFAULT NULL
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_EDU
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_EDU" 
   (	"EDU_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0) DEFAULT NULL, 
	"EDU_SCHOOL_NAME" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"EDU_STATUS" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"EDU_YEAR" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"EDU_MONTH" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"EDU_DATE" VARCHAR2(200 BYTE)
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_LICEN
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_LICEN" 
   (	"LICEN_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0) DEFAULT NULL, 
	"LICEN_NAME" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"LICEN_SKILL_LEVEL" VARCHAR2(200 BYTE) DEFAULT NULL
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_QUALIFI
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_QUALIFI" 
   (	"QUALIFI_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0) DEFAULT NULL, 
	"QUALIFI_NAME" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"QUALIFI_GETDATE" DATE DEFAULT NULL
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_SKILL
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_SKILL" 
   (	"SKILL_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0) DEFAULT NULL, 
	"SKILL_PROJECT_NAME" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_STARTDATE" DATE DEFAULT NULL, 
	"SKILL_ENDDATE" DATE DEFAULT NULL, 
	"SKILL_CUSTOMER_COMP" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_WORK_COMP" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_APPLIED" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_INDUSTRY" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_ROLE" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_MODEL" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_OS" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_LANG" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_DBMS" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_COMM" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_TOOL" VARCHAR2(1000 BYTE) DEFAULT NULL, 
	"SKILL_ETC" VARCHAR2(1000 BYTE) DEFAULT NULL
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
--------------------------------------------------------
--  DDL for Table USER_INFO_TRAINING
--------------------------------------------------------

  CREATE TABLE "PRACTICE"."USER_INFO_TRAINING" 
   (	"TRAINING_IDX" NUMBER(11,0), 
	"USER_IDX" NUMBER(11,0) DEFAULT NULL, 
	"TRAINING_NAME" VARCHAR2(200 BYTE) DEFAULT NULL, 
	"TRAINING_STARTDATE" DATE DEFAULT NULL, 
	"TRAINING_ENDDATE" DATE DEFAULT NULL, 
	"TRAINING_AGENCY" VARCHAR2(200 BYTE) DEFAULT NULL
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "SYSTEM" ;
REM INSERTING into PRACTICE.BOARD
SET DEFINE OFF;
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (143,'[정완진TV] 비트코인 ''폭락''..."2만달러 또 무너졌다" [멋진아재TV]','[정완진TV] 비트코인 ''폭락''..."2만달러 또 무너졌다" [멋진아재TV] 

비트코인 ''폭락''..."2만달러 또 무너졌다"',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/fpQ4V4yriwc','1',1,'https://img.youtube.com/vi/fpQ4V4yriwc/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (144,'[무한대를본남자] 주판보다 암산이 더 빠르다고요?? 무한대의 수와 춤을 춘 인도 수학자 라마누잔｜방구석1열｜JTBC 190825 방송','신의 생각을 수학으로 증명하다!
천재 수학자 라마누잔 〈무한대를 본 남자〉',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/FjzKWWrVAGA','1',1,'https://img.youtube.com/vi/FjzKWWrVAGA/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (141,'[골라봐야지] 분노하고 함께 눈물 흘렸던 그때 그 사건들 잊지 말아야 합니다｜방구석1열｜JTBC 201115 방송 외','이 세상에서 절대로 다시는 일어나선 안되는 사건들',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/_PgGh3Y1w4M','1',2,'https://img.youtube.com/vi/_PgGh3Y1w4M/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (142,'[꼬꼬무2] 요약 ''임무는 김일성 암살'' 1968년 실미도에 끌려가 버림받은 청년들 | SBS NOW','1968년, 국가에 속아 실미도에 끌려갔던
청년들의 비극적 결말과 유언',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/VH95dStauAg','1',1,'https://img.youtube.com/vi/VH95dStauAg/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (145,'[아마데우스] 천재에 대한 흔한 환상? 지켜드릴 예정입니다. 레알찐천재와 찐천재의 대결?｜방구석1열｜JTBC 181116 방송','모차르트와 살리에리의 작곡 배틀
광기 어린 예술혼 〈아마데우스〉',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/wypDI5Kt5VE','1',1,'https://img.youtube.com/vi/wypDI5Kt5VE/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (146,'[파리넬리] 무대를 찢는 옥타브 귀신? 거세의 아픔을 천상의 목소리로 승화시킨 유럽 가왕?｜방구석1열｜JTBC 200426 방송','결핍에서 탄생한 천상의 목소리 〈파리넬리〉',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/pqAZazgR8Bc','1',1,'https://img.youtube.com/vi/pqAZazgR8Bc/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (147,'아픈 동생을 위해 캡사이신을 먹어주는 형이 있다?','최근 건강검진에서 이상이 생긴후
원식이형이 저한테 잘해주는데요
그래서 어디까지 해주나 한번 시도해봤습니다',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/2CW69oaf1lk','1',1,'https://img.youtube.com/vi/2CW69oaf1lk/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (148,'[사바하] 종교를 초월한 한국형 오컬트! 장재현 감독이 들려주는 사하바 속 숨은 이야기까지｜방구석1열｜JTBC 190622 방송','신이여! 어디 계시나이까?
종교를 초월한 한국형 오컬트 〈사바하〉',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/ai9m4M2EiNQ','1',1,'https://img.youtube.com/vi/ai9m4M2EiNQ/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (149,'[골라봐야지][비하인드?] ＂지금까지 이런 치킨은 없었다..＂ 믿고 보는 코미디 영화 극한직업 #방구석1열 #JTBC봐야지','불경기에 시작하는 코미디 영화는
대박난다는 이야기가 있어요..',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/pMg5-b7RdWM','1',1,'https://img.youtube.com/vi/pMg5-b7RdWM/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (150,'[10月의 무도] 남자 6호:내가 뭘 잘못했는데요?(억울) 다!!!!!? 우정촌에서 벌어지는 감성 추리? “짝꿍” 2편 #옛능 (MBC 20111022 방송)','[무도의 10월은 어땠을까?]
비 내리는 우정촌에서 피어나는 진한 우정..?
죽어!!!! 애정 어린 말이 오가는 일곱 남자의 자기 소개 시간..^^',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/RnKfb19iwiI','1',1,'https://img.youtube.com/vi/RnKfb19iwiI/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (151,'[10月의 무도] “거지 같이 하고 왔어!” 초면부터 물고 뜯는? 일곱 남자의 진정한 짝꿍 찾기!? “짝꿍” 1편 #옛능 (MBC 20111022 방송)','[무도의 10월은 어땠을까?]
사파리에서 뛰쳐나온 독특한 남자 1호?
족두리 밀려온다! 재치 있는 남자 2호?',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/JpC5RsxYOL8','1',1,'https://img.youtube.com/vi/JpC5RsxYOL8/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (152,'?경 존버당 축?무도 공식 미남?공식 한라봉?으로 추락해버린 역변의 제왕 노찌롱??♂ | 무한도전?오분순삭 MBC110326방송','*무한도전 다시 보기 ',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/t7sX3V5gVdI','1',1,'https://img.youtube.com/vi/t7sX3V5gVdI/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (153,'?경 존버당 축?무도 공식 미남?공식 한라봉?으로 추락해버린 역변의 제왕 노찌롱??♂ | 무한도전?오분순삭 MBC110326방송','?경 존버당 축?무도 공식 미남?공식 한라봉?으로 추락해버린 역변의 제왕 노찌롱??♂ | 무한도전?오분순삭 MBC110326방송
',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/t7sX3V5gVdI','1',1,'https://img.youtube.com/vi/t7sX3V5gVdI/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (154,'무한도전 - Infinite Challenge, 2013 ''Infinite Challenge'' Song Festival(4) #17, 2013 무한도전 가요제 20131026','☞ Did you enjoy this video? Plz click "like"!

☞ For more awesome videos, subscribe our channels!! Daily update available!

공식홈페이지  http://www.imbc.com/broad/tv/ent/chal...
방송시간  SAT 18:25~
Infinite Challenge(무한도전), 353회, EP353, 2013/10/26, MBC TV, Republic of Korea

형돈 녹음 시작, 지디가 원하는대로 다양한 창법으로 녹음
',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/o5P24q6VTCg','1',1,'https://img.youtube.com/vi/o5P24q6VTCg/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (155,'[Infinite Challenge] 무한도전 - fallen ''big 4 Emperor'' Hyeongdon in a recording studio 20150808','fallen ''big 4 Emperor'' Hyeongdon in a recording studio
Playlist for THIS episodes → https://www.youtube.com/playlist?list...
Click below for the latest "Infinite challenge” clips ↓↓↓↓↓↓↓↓↓↓↓↓',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/GlYJEiYX_V4','1',1,'https://img.youtube.com/vi/GlYJEiYX_V4/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (156,'못 본 사이 말 수가 는 오혁에 감동받은 유재석...!','오혁쓰',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/15hDfVc6wZ8','1',1,'https://img.youtube.com/vi/15hDfVc6wZ8/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (157,'【TVPP】Jeong Hyeong Don - The First Practicing with GD, 정형돈 - 형돈 & 지디의 첫 안무연습 @ Infinite Challenge','【TVPP】Jeong Hyeong Don - The First Practicing with GD, 정형돈 - 형돈 & 지디의 첫 안무연습 @ Infinite Challenge
',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/B5D7Z-hALKU','1',1,'https://img.youtube.com/vi/B5D7Z-hALKU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (158,'환상VS환장 그사이 어딘가 [예능맛ZIP/ 골목식당_BackStreet]','환상VS환장 그사이 어딘가.. [예능맛ZIP/ 골목식당_BackStreet]',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/Krsa7H7_eEE','1',1,'https://img.youtube.com/vi/Krsa7H7_eEE/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (159,'과연 김민재는 어릴때부터 천재였을까?? | 명보야 밥먹자 EP20_김형일 하 |','구독과 좋아요는 큰 힘이 됩니다!
많은 사랑과 관심 감사드립니다~!',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/FVxv_WFPM0s','1',2,'https://img.youtube.com/vi/FVxv_WFPM0s/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (160,'[꼬꼬무 42회 요약] ＂나는 죄를 짓지 않았어＂ 71년만에 밝혀진 억울한 옥살이의 전말은? | 꼬리에 꼬리를 무는 그날 이야기 (SBS방송)','#꼬꼬무 #꼬꼬무요약 #김복연',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/9juq98EjZa8','1',1,'https://img.youtube.com/vi/9juq98EjZa8/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (161,'화마 속에 나란히 앉아 사망한 모녀.. 범인은 누구? 여수 모녀 방화 살인사건｜그알 캐비닛','#그것이알고싶다 #그알캐비닛 #여수모녀방화살인사건',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/jz07UZw9CMs','1',1,'https://img.youtube.com/vi/jz07UZw9CMs/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (162,'[LIVE] 국회 법사위 전체회의 - 한동훈 장관 출석 / SBS','라이브 뉴스 채널 SBS 모바일24',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/hP-CBgCyBYU','1',2,'https://img.youtube.com/vi/hP-CBgCyBYU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (163,'[LIVE] 국회 법사위 전체회의 - 한동훈 장관 출석 / SBS','홈페이지: https://news.sbs.co.kr',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/hP-CBgCyBYU','1',2,'https://img.youtube.com/vi/hP-CBgCyBYU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (164,'[LIVE] 국회 법사위 전체회의 - 한동훈 장관 출석 / SBS','홈페이지: https://news.sbs.co.kr
애플리케이션: ''SBS 뉴스'' 앱 설치하고 제보
카카오톡: ''SBS 뉴스''와 친구 맺고 채팅',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/hP-CBgCyBYU','1',12,'https://img.youtube.com/vi/hP-CBgCyBYU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (165,'[LIVE] 국회 법사위 전체회의 - 한동훈 장관 출석 / SBS','카카오톡: ''SBS 뉴스''와 친구 맺고 채팅
페이스북: ''SBS 뉴스'' 검색해 메시지 전송
이메일: sbs8news@sbs.co.kr
문자: #6000',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/hP-CBgCyBYU','1',262,'https://img.youtube.com/vi/hP-CBgCyBYU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (166,'[자막뉴스] 중부고속도로만 타면 타이어 ''펑펑펑''...100여 건 피해 신고, 왜? / KBS 2022.08.29','집중 호우 속 중부고속도로 갓길에 비상등을 켠 차들이 줄지어 서 있습니다.

도로 위 파임, 이른바 포트홀에 타이어가 파손된 차량들입니다.',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/d9aXSv_KINU','1',2,'https://img.youtube.com/vi/d9aXSv_KINU/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (167,'박병호 감 잡았다! 한국 야구, 쿠바 완파하고 슈퍼라운드 진출 ※하이라이트※ / [2019 WBSC 프리미어12] / 스포츠머그','우리 야구대표팀이 쿠바를 꺾으며 3연승으로 2019 WBSC 프리미어12 조별 리그를 가볍게 통과했습니다. 4번 타자 박병호가 이번 대회 침묵을 깨는 멀티히트 1타점을 기록했습니다. 대표팀은 9일 오후 일본 도쿄로 떠나 11일 슈퍼라운드 첫 경기를 치릅니다. 스포츠머그가 대한민국과 쿠바의 경기 하이',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/hGgvzrekNJM&t=11s','1',2,'https://img.youtube.com/vi/hGgvzrekNJM&t=11s/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (168,'겨울의탑 고인물의 흔한 기교','은별',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/qorXyzNCeX8','1',2,'https://img.youtube.com/vi/qorXyzNCeX8/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (169,'[한국 근대사] 일제의 국권 침탈 과정 요약 정리｜''안중근은 왜 이토를 죽여야 했나'' - 한철호 교수｜차이나는 클라스｜JTBC 190306 방송','?요약 정리?',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/uI218O8u0sE','1',2,'https://img.youtube.com/vi/uI218O8u0sE/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (170,'[LIVE/JTBC 뉴스] 8월 29일 (월) 정치부회의 - 여당, 돌고 돌아 또 권성동 대행...이준석측 "다시 가처분"','8월 29일 (월) 정치부회의 주요뉴스',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/ViTWZQ2KF7k','1',2,'https://img.youtube.com/vi/ViTWZQ2KF7k/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (171,'[22/23 PL 4R] 노팅엄 vs 토트넘 해리 케인 활약상','노팅엄 포레스트 vs 토트넘 훗스퍼 해리 케인 활약상',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/QlW9l1IKNQE','1',5,'https://img.youtube.com/vi/QlW9l1IKNQE/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (172,'아이온 용계 ☆ 서예 ''루드라 드루와''','안녕하세요. 서예입니다ㅎㅎ',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/53cPOn1KKis','1',39,'https://img.youtube.com/vi/53cPOn1KKis/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (173,'와..미친.. 이 소재로 힐링 드라마를 만들어냈다고..? ㄷㄷ','드라마 ≪당신이 소원을 말하면≫, 1화~4화의 내용입니다.
채널 KBS에서 매주 수,목 밤 9시 50분 방영됩니다.',to_date('22/08/29','RR/MM/DD'),null,'https://www.youtube.com/embed/iJ3v8VSr_FM','1',26,'https://img.youtube.com/vi/iJ3v8VSr_FM/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (181,'타자 소리 너무 좋아...무접점 키보드 5종 타건감 비교 리뷰 & ASMR (토프레, 노뿌, 백축)','오늘은 에디터B와 함께하는 키보드 리뷰입니다. 
에디터B가 그간 꽁냥꽁냥 모은 기계식&무접점 키보드를 가지고 왔어요!
아니 정말 소리가 좋더라구요?? 약간의 ASMR 모먼트도 있으니 기분 좋게 들어주세요!',to_date('22/08/31','RR/MM/DD'),null,'https://www.youtube.com/embed/M77tXx8y7l8','zxczxc123',262,'https://img.youtube.com/vi/M77tXx8y7l8/0.jpg');
Insert into PRACTICE.BOARD (BOARD_ID,BOARD_TITLE,BOARD_CONTENT,BOARD_REG_DATE,BOARD_UP_DATE,BOARD_URL,MEM_ID,HIT,THUMBNAIL) values (230,'수륙양용 장갑차 KAAV(카브) 태풍 ''힌남노'' 수해지역 출동한 이유는?','(포항=뉴스1) 이종덕 기자,최창호 기자 = 불어난 물에 고립된 주민이 한국형 장갑차(KAAV)에 올라타 구조됐다. ',to_date('22/09/06','RR/MM/DD'),null,'https://www.youtube.com/embed/qGmrWV_rZk4','zxczxc123',6,'https://img.youtube.com/vi/qGmrWV_rZk4/0.jpg');
REM INSERTING into PRACTICE.CAL
SET DEFINE OFF;
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','일','1');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','월','2');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','화','3');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','수','4');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','목','5');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','금','6');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('1','토','7');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','일','8');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','월','9');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','화','10');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','수','11');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','목','12');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','금','13');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('2','토','14');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','일','15');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','월','16');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','화','17');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','수','18');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','목','19');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','금','20');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('3','토','21');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','일','22');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','월','23');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','화','24');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','수','25');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','목','26');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','금','27');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('4','토','28');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('5','일','29');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('5','월','30');
Insert into PRACTICE.CAL (WEEK,DAY,NUM_DAY) values ('5','화','31');
REM INSERTING into PRACTICE.DEPARTMENT
SET DEFINE OFF;
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (101,'컴퓨터공학과',100,'정보관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (102,'멀티미디어공학과',100,'멀티미디어관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (103,'소프트웨어공학과',100,'소프트웨어관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (201,'전자공학과',200,'전자제어관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (202,'기계공학과',200,'기계실험관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (203,'화학공학과',200,'화학실습관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (301,'문헌정보학과',300,'인문관');
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (100,'컴퓨터정보학부',10,null);
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (200,'메카트로닉스학부',10,null);
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (300,'인문사회학부',20,null);
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (10,'공과대학',null,null);
Insert into PRACTICE.DEPARTMENT (DEPTNO,DNAME,PART,BUILD) values (20,'인문대학',null,null);
REM INSERTING into PRACTICE.DEPT2
SET DEFINE OFF;
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('0001','사장실',null,'포항본사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1000','경영지원부','0001','서울지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1001','재무관리팀','1000','서울지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1002','총무팀','1000','서울지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1003','기술부','0001','포항본사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1004','H/W지원','1003','대전지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1005','S/W지원','1003','경기지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1006','영업부','0001','포항본사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1007','영업기획팀','1006','포항본사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1008','영업1팀','1007','부산지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1009','영업2팀','1007','경기지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1010','영업3팀','1007','서울지사');
Insert into PRACTICE.DEPT2 (DCODE,DNAME,PDEPT,AREA) values ('1011','영업4팀','1007','울산지사');
REM INSERTING into PRACTICE.EMP2
SET DEFINE OFF;
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19900101,'나사장',to_date('64/01/25','RR/MM/DD'),'0001','정규직','054)223-0001','음악감상',100000000,'대표이사',null);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19960101,'전부장',to_date('73/03/22','RR/MM/DD'),'1000','정규직','02)6255-8000','독서',72000000,'부장',19900101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19970201,'최일도',to_date('75/04/15','RR/MM/DD'),'1000','정규직','02)6255-8005','운동',50000000,'과장',19960101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19930331,'백원만',to_date('76/05/25','RR/MM/DD'),'1001','정규직','02)6255-8010','자전거타기',60000000,'차장',19960101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19950303,'천만득',to_date('73/06/15','RR/MM/DD'),'1002','정규직','02)6255-8020','마라톤',56000000,'과장',19960101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19966102,'일지매',to_date('72/07/05','RR/MM/DD'),'1003','정규직','052)223-4000','음악감상',75000000,'부장',19900101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19930402,'유관순',to_date('72/08/15','RR/MM/DD'),'1004','정규직','042)998-7005','등산',51000000,'과장',19966102);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19960303,'김문호',to_date('71/09/25','RR/MM/DD'),'1005','정규직','031)564-3340','등산',35000000,'대리',19966102);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19970112,'노정호',to_date('76/11/05','RR/MM/DD'),'1006','정규직','054)223-4500','수영',68000000,'부장',19900101);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (19960212,'이윤나',to_date('72/12/15','RR/MM/DD'),'1007','정규직','054)223-4600',null,49000000,'과장',19970112);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000101,'이태백',to_date('85/01/25','RR/MM/DD'),'1008','계약직','051)123-4567','등산',30000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000102,'김설악',to_date('83/03/22','RR/MM/DD'),'1009','계약직','031)234-5678','낚시',30000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000203,'최오대',to_date('82/04/15','RR/MM/DD'),'1010','계약직','02)2345-6789','바둑',30000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000334,'박지리',to_date('81/05/25','RR/MM/DD'),'1011','계약직','053)456-7890','노래',30000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000305,'정북악',to_date('80/06/15','RR/MM/DD'),'1008','수습직','051)567-8901','독서',22000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20006106,'유도봉',to_date('80/07/05','RR/MM/DD'),'1009','수습직','031)678-9012','술',22000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000407,'윤주왕',to_date('80/08/15','RR/MM/DD'),'1010','수습직','02)2789-0123','오락',22000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000308,'강월악',to_date('80/09/25','RR/MM/DD'),'1011','인턴직','053)890-1234','골프',20000000,null,19960212);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000119,'장금강',to_date('80/11/05','RR/MM/DD'),'1004','인턴직','042)901-2345','술',20000000,null,19930402);
Insert into PRACTICE.EMP2 (EMPNO,NAME,BIRTHDAY,DEPTNO,EMP_TYPE,TEL,HOBBY,PAY,POSITION,PEMPNO) values (20000210,'나한라',to_date('80/12/15','RR/MM/DD'),'1005','인턴직','031)345-3456','독서',20000000,null,19960303);
REM INSERTING into PRACTICE.EXAM_01
SET DEFINE OFF;
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9411,97);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9412,78);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9413,83);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9414,62);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9415,88);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9511,92);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9512,87);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9513,81);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9514,79);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9515,95);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9611,89);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9612,77);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9613,86);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9614,82);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9615,87);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9711,91);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9712,88);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9713,82);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9714,83);
Insert into PRACTICE.EXAM_01 (STUDNO,TOTAL) values (9715,84);
REM INSERTING into PRACTICE.GIFT
SET DEFINE OFF;
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (1,'참치세트',1,100000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (2,'샴푸세트',100001,200000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (3,'세차용품세트',200001,300000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (4,'주방용품세트',300001,400000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (5,'산악용자전거',400001,500000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (6,'LCD모니터',500001,600000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (7,'노트북',600001,700000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (8,'벽걸이TV',700001,800000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (9,'드럼세탁기',800001,900000);
Insert into PRACTICE.GIFT (GNO,GNAME,G_START,G_END) values (10,'양쪽문냉장고',900001,1000000);
REM INSERTING into PRACTICE.GOGAK
SET DEFINE OFF;
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010001,'서진수','7510231369824',980000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010002,'서재수','7502241128467',73000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010003,'이미경','7506152123648',320000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010004,'김재수','7512251063421',65000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010005,'박동호','7503031639826',180000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010006,'김신영','7601232186327',153000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010007,'신은경','7604212298371',273000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010008,'오나라','7609112118379',315000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010009,'김설희','7601202378641',542000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010010,'임세현','7610122196482',265000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010011,'최순규','7711291186223',110000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010012,'정현영','7704021358674',99000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010013,'안광훈','7709131276431',470000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010014,'모병환','7702261196365',298000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010015,'노정호','7712141254963',420000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010016,'이윤나','7808192157498',598000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010017,'안은수','7801051776346',625000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010018,'인영민','7808091786954',670000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010019,'김지영','7803242114563',770000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010020,'허우','7802232116784',730000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010001,'서진수','7510231369824',980000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010002,'서재수','7502241128467',73000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010003,'이미경','7506152123648',320000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010004,'김재수','7512251063421',65000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010005,'박동호','7503031639826',180000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010006,'김신영','7601232186327',153000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010007,'신은경','7604212298371',273000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010008,'오나라','7609112118379',315000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010009,'김설희','7601202378641',542000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010010,'임세현','7610122196482',265000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010011,'최순규','7711291186223',110000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010012,'정현영','7704021358674',99000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010013,'안광훈','7709131276431',470000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010014,'모병환','7702261196365',298000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010015,'노정호','7712141254963',420000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010016,'이윤나','7808192157498',598000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010017,'안은수','7801051776346',625000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010018,'인영민','7808091786954',670000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010019,'김지영','7803242114563',770000);
Insert into PRACTICE.GOGAK (GNO,GNAME,JUMIN,POINT) values (20010020,'허우','7802232116784',730000);
REM INSERTING into PRACTICE.HAKJUM
SET DEFINE OFF;
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('A+ ',96,100);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('A0 ',90,95);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('B+ ',86,89);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('B0 ',80,85);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('C+ ',76,79);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('C0 ',70,75);
Insert into PRACTICE.HAKJUM (GRADE,MIN_POINT,MAX_POINT) values ('D  ',0,69);
REM INSERTING into PRACTICE.IMAGE
SET DEFINE OFF;
REM INSERTING into PRACTICE.MEMBER
SET DEFINE OFF;
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('1','이창희','1234','manager',to_date('22/08/16','RR/MM/DD'),null,'kikk789',null,'1.1.1.1','2.2.2.2','kakk789@naver.com',null,null,null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('qqq','qqq','qqq',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'qqq',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('www','www','www',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'www',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('rrr','rrr','rrr',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'rrr',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('aaa','aaa','aaa',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'aaa',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('mmm','bbb','nnn',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'vvv',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('zxc','zxc','zxc',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'zxc',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('ccc','ccc','ccc',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'ccc',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('hhh','333','111',null,to_date('22/08/26','RR/MM/DD'),to_date('22/08/26','RR/MM/DD'),null,null,null,null,'444',null,'남자',null);
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('zxczxc123','수정','1234','user',to_date('22/08/31','RR/MM/DD'),to_date('22/09/08','RR/MM/DD'),null,null,null,null,'1234@google.com',null,'남자','1234');
Insert into PRACTICE.MEMBER (MEM_ID,MEM_NAME,PASSWORD,AUTH,REGIST_DATE,UPDATE_DATE,REGIST_ID,UPDATE_ID,REGIST_IP,UPDATE_IP,EMAIL,MEM_IMG,MEM_SEX,WANTTOSAY) values ('qwe123','이창희qwe','1234','user',to_date('22/09/01','RR/MM/DD'),to_date('22/09/01','RR/MM/DD'),null,null,null,null,'qwe@naver.com',null,'남자',null);
REM INSERTING into PRACTICE.P_GRADE
SET DEFINE OFF;
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('주임',0,24,1,2,12000000,29990000);
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('대리',25,28,3,5,30000000,45000000);
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('과장',29,32,6,8,45010000,51000000);
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('차장',33,36,9,10,51010000,60000000);
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('부장',37,40,11,13,60010000,75000000);
Insert into PRACTICE.P_GRADE (POSITION,S_AGE,E_AGE,S_YEAR,E_YEAR,S_PAY,E_PAY) values ('이사',41,55,14,99,75010000,100000000);
REM INSERTING into PRACTICE.PROFESSOR
SET DEFINE OFF;
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (1001,'조인형','captain','정교수',550,to_date('80/06/23','RR/MM/DD'),100,101,'captain@abc.net','http://www.abc.net');
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (1002,'박승곤','sweety','조교수',380,to_date('87/01/30','RR/MM/DD'),60,101,'sweety@abc.net','http://www.abc.net');
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (1003,'송도권','powerman','전임강사',270,to_date('98/03/22','RR/MM/DD'),null,101,'pman@power.com','http://www.power.com');
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (2001,'양선희','lamb1','전임강사',250,to_date('01/09/01','RR/MM/DD'),null,102,'lamb1@hamail.net',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (2002,'김영조','number1','조교수',350,to_date('85/11/30','RR/MM/DD'),80,102,'number1@naver.com','http://num1.naver.com');
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (2003,'주승재','bluedragon','정교수',490,to_date('82/04/29','RR/MM/DD'),90,102,'bdragon@naver.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (3001,'김도형','angel1004','정교수',530,to_date('81/10/23','RR/MM/DD'),110,103,'angel1004@hanmir.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (3002,'나한열','naone10','조교수',330,to_date('97/07/01','RR/MM/DD'),50,103,'naone10@empal.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (3003,'김현정','only-u','전임강사',290,to_date('02/02/24','RR/MM/DD'),null,103,'only_u@abc.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4001,'심슨','simson','정교수',570,to_date('81/10/23','RR/MM/DD'),130,201,'chebin@daum.net',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4002,'최슬기','gogogo','조교수',330,to_date('09/08/30','RR/MM/DD'),null,201,'gogogo@def.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4003,'박원범','mypride','조교수',310,to_date('99/12/01','RR/MM/DD'),50,202,'mypride@hanmail.net',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4004,'차범철','ironman','전임강사',260,to_date('09/01/28','RR/MM/DD'),null,202,'ironman@naver.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4005,'바비','standkang','정교수',500,to_date('85/09/18','RR/MM/DD'),80,203,'standkang@naver.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4006,'전민','napeople','전임강사',220,to_date('10/06/28','RR/MM/DD'),null,301,'napeople@jass.com',null);
Insert into PRACTICE.PROFESSOR (PROFNO,NAME,ID,POSITION,PAY,HIREDATE,BONUS,DEPTNO,EMAIL,HPAGE) values (4007,'허은','silver-her','조교수',290,to_date('01/05/23','RR/MM/DD'),30,301,'silver-her@daum.net',null);
REM INSERTING into PRACTICE.REPLY
SET DEFINE OFF;
Insert into PRACTICE.REPLY (REPLY_ID,REPLY_CONTENT,REPLY_GROUP,REPLY_DEPTH,REPLY_PARENT,REPLY_ORDER,REPLY_DATE,REPLY_UPDATE,MEM_ID,BOARD_ID) values (903,'12',1,2,902,3,to_date('22/09/01','RR/MM/DD'),to_date('22/09/01','RR/MM/DD'),'zxczxc123',181);
Insert into PRACTICE.REPLY (REPLY_ID,REPLY_CONTENT,REPLY_GROUP,REPLY_DEPTH,REPLY_PARENT,REPLY_ORDER,REPLY_DATE,REPLY_UPDATE,MEM_ID,BOARD_ID) values (904,'321',1,1,901,1,to_date('22/09/01','RR/MM/DD'),to_date('22/09/01','RR/MM/DD'),'qwe123',181);
Insert into PRACTICE.REPLY (REPLY_ID,REPLY_CONTENT,REPLY_GROUP,REPLY_DEPTH,REPLY_PARENT,REPLY_ORDER,REPLY_DATE,REPLY_UPDATE,MEM_ID,BOARD_ID) values (901,'1111',1,0,0,1,to_date('22/09/01','RR/MM/DD'),to_date('22/09/01','RR/MM/DD'),'zxczxc123',181);
Insert into PRACTICE.REPLY (REPLY_ID,REPLY_CONTENT,REPLY_GROUP,REPLY_DEPTH,REPLY_PARENT,REPLY_ORDER,REPLY_DATE,REPLY_UPDATE,MEM_ID,BOARD_ID) values (902,'113',1,1,901,2,to_date('22/09/01','RR/MM/DD'),to_date('22/09/01','RR/MM/DD'),'zxczxc123',181);
REM INSERTING into PRACTICE.STUDENT
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_CAREER
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_EDU
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_LICEN
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_QUALIFI
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_SKILL
SET DEFINE OFF;
REM INSERTING into PRACTICE.USER_INFO_TRAINING
SET DEFINE OFF;
