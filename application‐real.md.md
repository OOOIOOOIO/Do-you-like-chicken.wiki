```
spring:
  config:
    activate:
      on-profile: real
  mvc:
    throw-exception-if-no-handler-found: true 
  web:
    resources:
      add-mappings: false 
  redis:
    host: -
    port: 6379 
  session:
    store-type: redis
  datasource:
    url: jdbc:mysql://{-}?useSSL=false&allowPublicKeyRetrieval=true&&characterEncoding=UTF-8&serverTimezone=UTC
    username: chicken
    password: chicken
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    open-in-view: false
    database: mysql
    show-sql: true
    hibernate:
      ddl-auto: none
    properties:
      hibernate:
        format_sql: true
        default_batch_fetch_size: 500
        dialect:
          storage_engine: innodb
  servlet:
    multipart:
      max-file-size: 100MB
      max-request-size: 100MB

cloud:
  aws:
    credentials:
      access-key: -
      secret-key: -
    region:
      static: ap-northeast-2
    stack:
      auto: false
    s3:
      bucket: -
```