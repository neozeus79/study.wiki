# 빅데이터란 무엇인가?
* 빅데이터의 3대 요소
![](https://t1.daumcdn.net/cfile/tistory/125FFF3A50A709C41C)
https://t1.daumcdn.net/cfile/tistory/125FFF3A50A709C41C
  * 크기(volumn)
    * 수십 테라바이트, 페타 바이트
  * 속도(velocity)
    * 빠른 데이터 처리
  * 다양성(variety)
    * 정형 (structured)
    * 반정형 (semi-structured)
    * 비정형 (unstructured)

# 하둡이란 무엇인가?
![](https://t1.daumcdn.net/cfile/tistory/2315EF5058D3A77A1C)
* google이 발표한 논문(Google File System, MapReduce)을 더그커팅이 구현한 결과물
* 오픈소스 검색엔진 너치(nutch)에 적용하기 위해 시작
* 2008년 아파치 최상위 프로젝트로 승격
* 분산 파일 시스템 HDFS(Hadoop Distributed File System)에 데이터를 저장하여 분산 처리 시스템인 MapReduce를 이용하여 데이터 처리 방식

# 왜 하둡인가? 
* Hadoop vs. RDBMS
  * Hadoop
    * 라이센스 비용: 오픈소스 프로젝트여서 소프트웨어 라이센스 비용에 대한 부담이 없음.
    * scale-out
    * 데이터 처리 방식: 여러대의 서버에 데이터를 저장하고, 데이터가 저장된 각 서버에서 동시에 데이터를 처리하는 방식
    * 장점: 저렴한 구축 비용, 비용 대비 빠른 데이터 처리, 장애를 대비한 특성(데이터 복제본 저장을 통한 데이터 유실이나 장애 발생 때 데이터 복구 가능)
  * RDBMS(관계형 데이터베이스)
    * 정형 데이터의 경우 저장하는데 용이하지만, 웹로그와 같은 비정형 데이터들은 RDBMS에 적재하기에는 크기가 너무 큼
    * 상용 RDBMS 가 설치된 곳은 대부분 고가의 장비여서 무작정 장비를 늘리기에는 비용 문제가 있음
    * 라이센스 비용: 비용 부담 있음.
    * scale-up
    * 데이터 처리 방식: 데이터가 저장된 서버에서 데이터를 처리

* Haooop Ecosystem

  ![](https://t1.daumcdn.net/cfile/tistory/243BC75057F265E407)
  * hadoop을 효율적으로 사용하기 위한 다양한 서브 프로젝트 제공
    * 코디네이터: zookeeper
    * 리소스 관리: yarn, mesos
    * 데이터 저장: Hbase, Mesos
    * 데이터 수집: Chuckwa, Flume, Scribe, Sqoop, Hiho, Kafka
    * 데이터 처리: Pig, Mahout, Spark, Impala, Presto, Hive, Tajo
    * 워크플로우 관리: oozie. Airflow, Azkaban, Nifi
    * 데이터 시각화: Zepplin
    * 데이터 직렬화: Avro, Thrift

# 하둡에 대한 오해
* RDBMS를 대체한다?
  * 대체하는 것이 아닌 상호 보완적인 관계
    * 분석을 위한 데이터 처리시 거치는 ETL과정에 도움을 줌
  * 하둡은 트랜젝션이나 무결성이 반드시 보장되어야 하는 시스템(제품 구매, 인터넷뱅킹 등...)에 적합하지 않음. 
    * 데이터 무결성이 중요한 데이터는 트랜젝션 별로 무결성을 보장하는 RDBMS에서 처리
    * 배치성으로 데이터를 처리하고, 저장하는 것은 hadoop에서 처리
* 하둡은 NoSQL이다?
  * RDBMS가 아니지만, NoSQL도 아니다.
    * 하둡이 데이터베이스 시스템의 역할을 수행하는 것은 아님.
  * NoSQL?
    * 관계형 데이터 모델이나 SQL문을 사용하지 않는 데이터베이스 시스템(혹은 저장소)
    * No SQL or Not Only SQL
    * RDBMS가 분산 환경에 적합하지 않아서 이를 극복하기 위해 고안된 것
    * RDBMS가 엔티티간의 관계에 중점을 두고 테이블 구조를 설계하는 방식이라면,
    * NoSQL은 키와 값의 쌍으로만 이루어짐. 인덱스와 데이터로 분리되어 별도로 운영됨. 조인이 없고, 데이터를 하나의 집합된 형태로 저장함(RBBMS는 row 단위), 샤딩이라는 기능이 있어서 데이터를 분할해 다른 서버에 나누어 저장

# Hadoop 
# HDFS (Hadoop Distributed File System)