// ko

docs: https://clickhouse.com/docs/en/intro

## ClickHouse란
***
간단하게 설명하자면  컬럼지향형 DBMS로 설계되어 OnLine Analytical Processing(OLAP)에 적합하다는 특성을 가지고 있다.


## OLAP란
***
철자에서 알 수 있듯이 OLAP는 데이터 웨어하우스나 데이터 레이크와 같이 대량의 데이터를 쿼리등을 통해 분석을 실행하는 기술이라고 알 수 있다.

ref : 
> https://ko.wikipedia.org/wiki/%EC%98%A8%EB%9D%BC%EC%9D%B8_%EB%B6%84%EC%84%9D_%EC%B2%98%EB%A6%AC

> https://www.ibm.com/kr-ko/topics/olap

> https://aws.amazon.com/ko/what-is/olap


## 왜 사용하는가?
***
우선 문서와 랜딩페이지를 보았을때 몇가지 이유를 생각해보았는데

1. 컬럼지향 DBMS와 ClickHouse의 특징으로 인해 데이터조회가 빠르다는 특징을 가진다.
> https://clickhouse.com/docs/en/concepts/why-clickhouse-is-so-fast#performance-when-inserting-data

2. 여러 데이터 소스를 intergration이 가능한데 지원폭이 생각보다 많다.
> https://clickhouse.com/docs/en/integrations

3. 오픈소스이다. 다른 DW용 DBMS로는 [SAP IQ(Sybase IQ)](https://help.sap.com/docs/SAP_IQ), [MariaDB ColumnStore](https://mariadb.com/kb/en/mariadb-columnstore/+questions/), [Teradata](https://www.teradata.com/), [Apache Kylin](https://kylin.apache.org/)등이 있지만 오픈소스는 그렇게 많지는 않다.














// en
docs: https://clickhouse.com/docs/en/intro