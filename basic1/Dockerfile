# 별다른 설정없이도, 상황에 따라 컨테이너 내부에 경량화 리눅스가 설치됨
# 컨테이너 내에서 사용할 java 설치
FROM eclipse-temurin:17-jdk-alpine

# 작업 디렉토리 설정
WORKDIR /app

# localhost의 파일을 컨테이너내의 /app폴더로 복사
COPY HelloWorld1.java /app

# RUN : 이미지 빌드 과정
# 컨테이너 내부에서 javac 를 통해 class파일을 생성
RUN javac HelloWorld1.java

# CMD : 컨테이너 실행시 사용되는 명령어. 일반적으로 배열형식의 명령문 사용
CMD ["java", "HelloWorld1"]

# 도커이미지 생성
# docker build -t 이미지명:태그명(버전) -f 도커파일위치 빌드컨텍스트위치

# 도커컨테이너 실행
# docker run 이미지명:버전명