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
Commands
```
$docker-compose -f docker-compose.yml build
$docker-compose -f docker-compose.yml up -d
$docker-compose -f docker-compose.yml ps
$docker-compose -f docker-compose.yml down
```
