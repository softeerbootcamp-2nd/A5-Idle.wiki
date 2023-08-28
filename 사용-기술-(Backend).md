# Github Actions

이번 프로젝트에서 Github Actions를 통한 CI/CD 환경을 구축했다.

### CI

- Continuous Integrity, 지속적 통합을 믜미한다.
- 코드를 빈번하게(자주) 통합시키는 것을 의미
- 이때, 테스트와 빌드를 자동화시켜줌으로써 불필요한 인력 낭비를 줄일 수 있다.

### CD

- Continuous Delivery or Continuous Deployment
- 지속적인 서비스 제공 or 지속적인 배포를 의미한다.
- 지속적인 서비스 제공은 공유 리포지토리로 자동으로 release 하는 것을 의미한다.
- 지속적인 배포는 프로덕션 레벨까지 자동으로 배포하는 것을 의미한다.

### Github Actions

- Github에서 출시한 빌드, 테스트, 배포 파이프라인을 자동화할 수 있는 CI/CD 플랫폼
- 리포지토리에서 특정 이벤트 발생 시 다양한 상황을 발생시킬 수 있다.
- GitHub Actions에서 작업(Job)이란 독립된 가상 머신 또는 컨테이너에서 돌아가는 하나의 처리 단위를 의미한다.
- 각 작업은 하나 이상의 steps로 구성되어 있다.
- yaml 파일 형식으로 코드 관리

### CI 코드 실행 흐름

1. be-develop 브렌치에 PR 생성 시 해당 코드 실행
2. 리포지토리의 코드를 불러온다.
3. JDK 11 버전 설치
4. gradlew에 권한 부여
5. 전체 테스트 코드 실행
6. Jacoco Test Coverage Report 출력

```yaml
name: Idle Backend Project CI/CD build
on:
  push:
    branches:
      - be-main
  pull_request:
    branches:
      - be-develop
jobs:
  
  test:
    if: ${{github.event_name == 'pull_request'}}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          java-version: 11
          distribution: 'temurin'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
        working-directory: ./backend

      - name: Test with Gradle
        run: ./gradlew test
        working-directory: ./backend

      - name: Jacoco Test Converage Report
        id: jacoco
        uses: madrapps/jacoco-report@v1.2
        with:
          title: 📝 Test Coverage Report
          paths: ${{ github.workspace }}/backend/build/reports/jacoco/test/jacocoTestReport.xml
          token: ${{ secrets.GITHUB_TOKEN }}
          min-coverage-overall: 80
          min-coverage-changed-files: 50
```

### CD 코드 실행 흐름

1. be-main 브렌치에 push 이벤트 발생 시 CD 코드 실행
2. 리포지토리의 코드를 불러온다.
3. JDK 11 버전 설치
4. Github Secret으로 관리하고 있는 변수들을 application.yml에 주입해준다.
5. gradlew 권한 부여하고 빌드
6.  빌드된 jar 파일을 이미지화하고 도커 허브에 로그인하여 푸시한다.
7. EC2 배포 서버에 접속하여 도커 pull을 받고 도커 컴포즈를 통해 컨테이너를 띄운다.

```yaml
name: Idle Backend Project CI/CD build
on:
  push:
    branches:
      - be-main
  pull_request:
    branches:
      - be-develop
jobs:
  deploy:
    if: ${{github.event_name == 'push'}}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          java-version: 11
          distribution: 'temurin'

      - name: Set Yaml
        run: |
          cd ./backend/src/main/resources
          sed -i 's|${EC2_MYSQL_URL}|${{ secrets.EC2_MYSQL_URL }}|' application-prod.yml
          sed -i 's|${EC2_MYSQL_USERNAME}|${{ secrets.EC2_MYSQL_USERNAME }}|' application-prod.yml
          sed -i 's|${EC2_MYSQL_PASSWORD}|${{ secrets.EC2_MYSQL_PASSWORD }}|' application-prod.yml

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
        working-directory: ./backend

      - name: Build with Gradle
        run: ./gradlew build -x test
        working-directory: ./backend

      - name: Docker Hub login
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Docker Hub build and push
        run: |
          docker build -t ${{ secrets.DOCKER_USERNAME }}/idle:latest ./backend
          docker images
          docker push ${{ secrets.DOCKER_USERNAME }}/idle:latest
      
      - name: Build and Deploy to EC2
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_KEY }}
          port: ${{ secrets.EC2_SSH_PORT }}
          script: |
            sudo docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
            sudo docker rm -f $(docker ps -qa)
            sudo docker pull ${{ secrets.DOCKER_USERNAME }}/idle:latest
            sudo docker-compose up -d
            sudo docker image prune -f
```


# API 성능 개선


# 판매량 데이터 스케줄러