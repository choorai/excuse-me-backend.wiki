# 0. 개요
## (1) 전반적 구조
![image](https://github.com/choorai/excuse-me-backend/assets/81295661/bca24a95-883e-4c73-ab95-61dee3e7e8d3)

이 부분에서 filebeat는 로컬에 띄울 것이고 (아래 docker-compose 활용해서 같이 띄워도되는데 !!! 자꾸 실패해서 일단 분리)
나머지 elk는 docker-compose 활용해서 띄울 것


# 1. ELK 스택 로컬에 띄우기

[참조블로그](https://devbksheen.tistory.com/entry/ELK-Filebeat%EB%A1%9C-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EB%A1%9C%EA%B7%B8-%EC%88%98%EC%A7%91%ED%95%98%EA%B8%B0with-Spring-Boot)


## (1) 
[해당 레포](https://github.com/deviantony/docker-elk) 클론 받기

### 환경변수 설정
.env 파일 열어서 
- ELASTIC_PASSWORD
- LOGSTASH_INTERNAL_PASSWORD
- KIBANA_SYSTEM_PASSWORD
수정해주기 ( -> changeme가 초기비밀번호)

### ElasticSearch 설정
`elasticsearch/config/elasticsearch.yml` 수정
```
```


### Logstash 설정
`logstash/pipeline/logstash.conf` 수정

```
input {
        beats {
                port => 5044
        }
}

output {
        elasticsearch {
                hosts => "http://elasticsearch:9200"
                user => "elastic"
                password => "${LOGSTASH_INTERNAL_PASSWORD}"
                index => "logstash-%{+YYYY.MM.dd}"
        }
}
```

### 컨테이너 실행
`docker-compose build && docker-compose up -d`

### 접속해보기
`localhost:5601` 접속해서
- id : elastic
- pw : 설정한 pw
로 로그인


# 2. filebeat 연결하기 (*추후 내용 정리 할 것)
![image](https://github.com/choorai/excuse-me-backend/assets/81295661/dd94f38f-d5b2-4448-bc6f-df560e3f7208)


- 해당 레포 아래 filebeat 폴더 만들고 filebeat.yml 생성

- dockerfile 생성
- filebeat.yml작성 -> 
filebeat.inputs:
- type: log
  enabled: true
  paths:
  - /logs/*.log


output.logstash:
 hosts: ["logstash:5044"]

- logstash.conf수정


- 띄우니까?  

로그스태시 에러 발생
logstash-1       | [2024-03-13T14:07:47,714][WARN ][logstash.outputs.elasticsearch][main] Attempted to resurrect connection to dead ES instance, but got an error {:url=>"http://logstash_internal:xxxxxx@elasticsearch:9200/", :exception=>LogStash::Outputs::ElasticSearch::HttpClient::Pool::BadResponseCodeError, :message=>"Got response code '401' contacting Elasticsearch at URL 'http://elasticsearch:9200/'"}

https://hstory0208.tistory.com/entry/ELK-Logstash-401-Unauthorized-%EC%97%90%EB%9F%AC

-> logstash.conf 기본계정 elastic 으로 바꿈

해결


띄웠더니?
![image](https://github.com/choorai/excuse-me-backend/assets/81295661/7c768d14-cf22-465f-ad1d-555b55cdf6ce)


이제 Elastic의 index를 설정을 위해 메뉴에서 Management의 Stack Management 클릭

Kibana의 index Patterns 로 진입한다. 아래와 같은 index patterns을 등록 할 수 있다


해주니까
<img width="1267" alt="스크린샷 2024-03-13 오후 11 32 59" src="https://github.com/choorai/excuse-me-backend/assets/81295661/b101e086-0cdd-4546-9661-0b48d255202e">

요런 창이 뜸


근데 뭔지 모르겠음


http://localhost:9200/access-log/_search

쳐서 들어가보면
{"took":2,"timed_out":false,"_shards":{"total":1,"successful":1,"skipped":0,"failed":0},"hits":{"total":{"value":0,"relation":"eq"},"max_score":null,"hits":[]}}

이런 상황
뭔 정보가 없느 ㄴ느낌?


https://mangkyu.tistory.com/197

+백로그 : 로깅 메세지 파싱하기

인덱스 이름 바꿔봄


몰라

근데 걍 docker container 내에 log 폴더에? .log 파일들이 안잡힘

-> filebeat 컨테이너내에 폴더 이름이 ㅣogs네


https://www.inflearn.com/questions/756481/docker-compose-yml-%EC%88%98%EC%A0%95%ED%9B%84-restart-%ED%95%A0%EB%95%8C-%EB%AC%B8%EC%9D%98-%EB%93%9C%EB%A0%A4%EC%9A%94

참조해서 다시 up

      - /Users/joungminju/IdeaProjects/excuse-me-backend/log:/usr/share/filebeat/log

이렇게 바꾸니까 log파일 잡힘

그럼 저거 바라보게 수정해야하지 않나


### 너~~~무 안돼서 새로 시도해야겠다

    paths:
      - usr/share/filebeat/log/*.log


<img width="357" alt="스크린샷 2024-03-14 오전 12 26 30" src="https://github.com/choorai/excuse-me-backend/assets/81295661/b3cf9c93-b779-4e48-ad78-1efc4ad43cb0">

.0.log 땜에 못잡나

logback 수정해도 뭐..
안뜬다
ㅎ ㅎ. . 



지금 문제 -> elk, filebeat 다 돌고 log 파일도 폴더내에 잡히는데 Filebeat -> stash로 보내주지 못하고 있음

https://velog.io/@gkqkehs7/Docker-volume%EC%99%80-Filebeat%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-%EC%84%9C%EB%B2%84-%EB%A1%9C%EA%B7%B8-%EC%88%98%EC%A7%91

위에꺼 함 보자


filebeat.yml 설정에서 logstash:5400 -> localhost:5400으로 변경
잘 되는지 확인해보려고 localhost:9200 접속 ->  <img width="1557" alt="스크린샷 2024-03-24 오후 4 30 50" src="https://github.com/choorai/excuse-me-backend/assets/81295661/df1c5cf4-46c0-4cc3-b5df-7189670a8325"> 에러 발생



로그스태시에 애초에 이벤트가 안와서 es에 index pattern이라는 메뉴가 안잡히는 것


https://velog.io/@ba93love/Docker-%EC%9C%84%EC%9D%98-%EC%9B%B9%EC%84%9C%EB%B2%84-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%B8%ED%8C%85-2-ELK-%EC%84%B8%ED%8C%85#elastic-search---elasticsearchconfigelasticsearchyml 

이거 보고 

에러 로그 찍힌거 보면서 해결해나가기

"logstash에서 2024-03-31T14:52:47,067][WARN ][logstash.outputs.elasticsearch][main] Attempted to resurrect connection to dead ES instance, but got an error {:url=>"http://elastic:xxxxxx@localhost:9200/", :exception=>LogStash::Outputs::ElasticSearch::HttpClient::Pool::HostUnreachableError, :message=>"Elasticsearch Unreachable: [http://localhost:9200/][Manticore::SocketException] Connect to localhost:9200 [localhost/127.0.0.1] failed: Connection refused"}" 에러나요

-> 
<img width="488" alt="스크린샷 2024-04-03 오후 11 19 12" src="https://github.com/choorai/excuse-me-backend/assets/81295661/651d1968-b85b-4d4d-a680-50f54e54ff71">


5601 접속하ㄱ니
<img width="823" alt="스크린샷 2024-04-03 오후 11 23 11" src="https://github.com/choorai/excuse-me-backend/assets/81295661/22d47934-6457-443e-8311-5b9468b996ea">
ㅎㅎㅎ..

elasticsearch.yml에
xpack.security.ena
<img width="836" alt="스크린샷 2024-04-03 오후 11 32 20" src="https://github.com/choorai/excuse-me-backend/assets/81295661/d90837a6-6357-4b50-b68c-62da9d7e00c2">
bled: false


kibana.yml에서 elasticsearch.ssl.verificationMode: "none"

해결 안됨

위의 문제 해결하기


그네 뭐 어쩌다보니 write EPROTO 1090D19AFFFF0000:error:0A00010B:SSL routines:ssl3_get_record:wrong version number:../deps/openssl/openssl/ssl/record/ssl3_record.c:354: 에러가 떴고


그래서 elasticsearch.hosts; 주소 https -> http로 변경함


근데 여전히 kibana->index patterns가 안뜸

logstash Connect to elasticsearch:9200 [elasticsearch/172.21.0.2] failed: Connection refused


### 너무 안돼서 새로 시작해야겠다~~~~~~~~~

https://dgjinsu.tistory.com/34
얘도 똑같ㅇㅌ이 data stream이 아예 안잡힘


https://velog.io/@tks7205/LogStash-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95filebeat-in-m2-mac
etc 내에 filebeat 폴더가 업슨ㄴ데.. (* docker에서 elk 띄우고 로컬에서 filebeat 띄우려고헀었음)

