FROM eclipse-temurin:17-jdk-alpine as stage1
WORKDIR /app
COPY gradle gradle
COPY src src
COPY build.gradle .
COPY gradlew .
COPY settings.gradle .

RUN chmod +x gradlew
RUN ./gradlew bootJar

# 두번째 스테이지: 이미지 경량화를 위해 스테이지 분리 작업
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY --from=stage1 /app/build/libs/*.jar ordersystem.jar
# ENTRYPOINT [ "java", "-jar", "build/libs/ordersystem-0.0.1-SNAPSHOT.jar" ] : 기존 jar 실행 명령어
ENTRYPOINT [ "java", "-jar", "ordersystem.jar" ]

EXPOSE 8080

# [참고용] Docker 이미지 빌드 명령어 
# docker build -t myordersystem:1.0.0 .

# 도커 컨테이너 실행
# docker run --name myspring -d -p 8081:8080 myordersystem:1.0.0 

# 도커 컨테이너 실행 시점에 컨테이너 밖 localhost로 환경변수 수정하여 주입
# docker run --name myspring -d -p 8081:8080 -e SPRING_DATASOURCE_URL=jdbc:mariadb://host.docker.internal:3306/order_system?useSSL=true -e SPRING_REDIS_HOST=host.docker.internal myordersystem:1.0.0 

