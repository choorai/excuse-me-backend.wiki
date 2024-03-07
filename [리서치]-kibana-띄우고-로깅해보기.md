# 0. 개요
## (1) 전반적 구조
![image](https://github.com/choorai/excuse-me-backend/assets/81295661/bca24a95-883e-4c73-ab95-61dee3e7e8d3)



# 1. ELK 스택 로컬에 띄우기

[참조블로그](https://devbksheen.tistory.com/entry/ELK-Filebeat%EB%A1%9C-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EB%A1%9C%EA%B7%B8-%EC%88%98%EC%A7%91%ED%95%98%EA%B8%B0with-Spring-Boot)


## (1) 
[해당 레포](https://github.com/deviantony/docker-elk) 클론 받기

### 환경변수 설정
.env 파일 열어서 
- ELASTIC_PASSWORD
- LOGSTASH_INTERNAL_PASSWORD
- KIBANA_SYSTEM_PASSWORD
수정해주기

### Logstash 설정
`logstash/pipeline/logstash.conf` 수정

```
input {
        beats {
                port => 5044
        }

        tcp {
                port => 50000
        }
}


## Add your filters / logstash plugins configuration here

output {
        elasticsearch {
                # filebeat에서 fields: index_name으로 넘어온 값을 인덱스로 전송
                index => "%{[fields][index_name]}"
                hosts => "elasticsearch:9200"
                user => "logstash_internal"
                password => "${LOGSTASH_INTERNAL_PASSWORD}"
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

