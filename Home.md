Welcome to the course-docker-java-spring-boot wiki!

docker-compose.yml
```
version: "3"
services:
  web: 
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8889:80"
```
