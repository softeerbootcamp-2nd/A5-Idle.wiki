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

Apache JMeter를 이용해 500명 동시 요청 부하테스트를 진행했다.

트림 조회 API, 내게 맞는 트림 찾기 시 기능 필터링 API에 대해서 성능이 낮은 결과를 확인했다.

성능 개선을 위해 3가지 방법을 적용했다.

### 캐시 적용
- 트림 조회 API와 내게 맞는 트림 찾기 필터링 API는 모든 사용자에게 같은 결과를 반환하기 때문에 캐시 적용이 가능하다고 판단했다.
- 큰 용량을 차지 하지 않기 때문에 스프링의 @Cacheable을 사용하기로 했다.

```java
@GetMapping
@Cacheable("trims")
public ResponseEntity<List<TrimSelectionResponse>> getAllTrims(@RequestParam String carTypeName) throws Exception {
    List<TrimSelectionResponse> response = trimService.findAllTrims(carTypeName);
    return ResponseEntity.ok(response);
}

@GetMapping(value = "/select/option") //선택지 선택시
@Cacheable("myTrim")
public ResponseEntity<List<MyTrimResponse>> findTrimsBySelectFunctions(@RequestParam List<Integer> functionIds) {
    List<MyTrimResponse> trimBySelectFunctions = myTrimService.findTrimBySelectFunctions(functionIds);
    return ResponseEntity.ok(trimBySelectFunctions);
}
```

> 트림 조회의 경우 캐시 적용 이전 10초 대에서 캐시 적용 후 2.7초로 성능 개선
> 

### 쿼리 및 로직 최적화
- 추가적인 성능 개선을 위해 쿼리 및 로직 최적화를 진행했다.
- 트림 조회의 경우 4개의 트림의 8개의 카테고리 마다 쿼리를 날려 총 32번의 쿼리 실행이 있었는데, 이를 4번으로 줄이고 로직 상에서 카테고리 별로 분류했다.

> 2.7초에서 2.1초로 0.6초의 성능 개선
> 

### DB 서버 분리
- 애플리케이션과 DB가 동일한 서버 내에 있었는데, DB 서버를 분리함으로써 CPU와 메모리 사용량에서 최적화된 결과를 얻을 수 있었다.
- DB 서버: t3.small

> 2.1에서 1.9초로 성능 개선
>


# 판매량 데이터 스케줄러