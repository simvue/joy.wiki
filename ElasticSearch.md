# 엘라스틱서치 실무 가이드
## 실습을 위한 엘라스틱서치 준비
* [엘라스틱서치 6.4.3 다운로드 URL](https://www.elastic.co/kr/downloads/past-releases/elasticsearch-6-4-3)
* [엘라스틱서치 6.4.3으로 빌드된 커스텀 플러그인 다운로드 URL](https://github.com/javacafe-project/elastic-book-etc/blob/master/plugin/elasticsearch-analysis-arirang-6.4.3.zip)
* [커스텀 플러그인 소스코드](https://github.com/javacafe-project/elasticsearch-plugin)
* [예제 인덱스 스냅숏](https://github.com/javacafe-project/elastic-book-snapshot/raw/master/book_backup.zip)
* [예제 프로젝트](http://github.com/javacafe-project/elastic-book)
* 주요 설정 항목 `config > elasticsearch.yml`
  * `cluster.name` 클러스터로 여러 노드를 하나로 묶을 수 있음. 여기서 클러스터명 지정함. `실습` javacafe-cluster
  * `node.name` 노드명 설정. 노드명 미지정 > 임의의 이름 자동 부여함. `실습` javacafe-node1
  * `path.data` 인덱스 경로 지정. `default` 엘라스틱서치 하위 data 디렉터리
  * `path.logs` 노드와 클러스터 로그 저장 경로 지정. `default` /path/to/logs
  * `path.repo` 인덱스를 백업하기 위한 스냅숏 경로 지정. 예제 스냅숏 경로 지정함. 기준 경로가 /es/book_backup 디렉터리라면 > `실습` path.repo: [C:\\es\\book_backup\\search_example", "C:\\es\\book_backup\\agg_example"](윈도우 환경)
  * `network.host` 특정IP만 접근 허용. 선택 허용 [1.1.1.1, 2.2.2.2] / 모두 허용 [0.0.0.0] 지정. IP 값 127.0.0.1 설정 > Develop Mode → Product Mode로 자동 변경됨. `실습` 모두 허용 [0.0.0.0]
  * `http.port` 서버 접근 가능 HTTP API 호출 포트 번호 지정. `default` 9200 
  * `transport.tcp.port` 클라이언트 접근 가능 TCP 포트. `default` 9300   
  * `discovery.zen.ping.unicast.hosts` 노드가 여러 개인 경우 유니캐스트(Unicast)로 활성화된 다른 서버를 찾는다. 클러스터로 묶인 노드(서버)의 IP를 지정하면 된다. 예) 노드 2개인 경우 [1.1.1.1, 2.2.2.2] `실습` 단일 노드로 미설정
  * `discovery.zen.minimum_master_nodes` 마스터 노드의 선출 기준이 되는 수를 지정함. `실습` 단일 노드로 미설정 
  * `node.master` 마스터 노드 동작 여부 지정. `실습` 마스터 노드와 데이터 노드의 역할을 함께 수행하도록 true 설정
  * `node.data` 데이터 노드 동작 여부 지정. `실습` 마스터 노드와 데이터 노드의 역할을 함께 수행하도록 true 설정