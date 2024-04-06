// ko

docs: https://clickhouse.com/docs/en/intro

## ClickHouse란
***
간단하게 설명하자면  컬럼지향형 DBMS로 설계되어 OnLine Analytical Processing(OLAP)에 적합하다는 특성을 가지고 있다.


## OLAP란
***
철자에서 알 수 있듯이 OLAP는 데이터 웨어하우스나 데이터 레이크와 같이 대량의 데이터를 쿼리등을 통해 분석을 실행하는 기술이라고 알 수 있다.

ref : 
- [Wikipedia - Online Analytical Processing](https://en.wikipedia.org/wiki/Online_analytical_processing)
- [IBM - OLAP](https://www.ibm.com/topics/olap)
- [AWS - What is OLAP?](https://aws.amazon.com/what-is/olap)


## 왜 사용하는가?
***
우선 문서와 랜딩페이지를 보았을때 몇가지 이유를 생각해보았는데

1. 컬럼지향 DBMS와 ClickHouse의 특징으로 인해 데이터조회가 빠르다는 특징을 가진다.
> [Performance When Inserting Data](https://clickhouse.com/docs/en/concepts/why-clickhouse-is-so-fast#performance-when-inserting-data)

2. 여러 데이터 소스를 intergration이 가능한데 지원폭이 생각보다 많다.
> [Integrations](https://clickhouse.com/docs/en/integrations)

3. 오픈소스이다. 다른 DW용 DBMS로는 [SAP IQ(Sybase IQ)](https://help.sap.com/docs/SAP_IQ), [MariaDB ColumnStore](https://mariadb.com/kb/en/mariadb-columnstore/+questions/), [Teradata](https://www.teradata.com/), [Apache Kylin](https://kylin.apache.org/)등이 있지만 오픈소스는 그렇게 많지는 않다.


<br/>
// en

## What is ClickHouse
***
Simply put, ClickHouse is designed as a column-oriented DBMS, which makes it suitable for Online Analytical Processing (OLAP).

## OLAP
***
As the name suggests, OLAP is a technology for analyzing large amounts of data through queries, commonly used in data warehouses and data lakes.

Reference:
- [Wikipedia - Online Analytical Processing](https://en.wikipedia.org/wiki/Online_analytical_processing)
- [IBM - OLAP](https://www.ibm.com/topics/olap)
- [AWS - What is OLAP?](https://aws.amazon.com/what-is/olap)

## Why Use ClickHouse?
***
After reviewing the documentation and landing page, several reasons come to mind:

1. Thanks to the features of column-oriented DBMS and ClickHouse, it boasts fast data retrieval.
   - [Performance When Inserting Data](https://clickhouse.com/docs/en/concepts/why-clickhouse-is-so-fast#performance-when-inserting-data)

2. It supports integration with various data sources
   - [Integrations](https://clickhouse.com/docs/en/integrations)

3. ClickHouse is written by open-source. While there are other DBMS for OLAP like [SAP IQ(Sybase IQ)](https://help.sap.com/docs/SAP_IQ), [MariaDB ColumnStore](https://mariadb.com/kb/en/mariadb-columnstore/+questions/), [Teradata](https://www.teradata.com/), [Apache Kylin](https://kylin.apache.org/), pretty hard to find project written by open-source.



