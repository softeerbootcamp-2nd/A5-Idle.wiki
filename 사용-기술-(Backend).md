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
---

기존엔 구매율을 임의 더미데이터로 관리했다. 하지만 판매 데이터를 가지고 계산하는게 더 맞다고 판단이 들었다. 먼저 판매 더미 데이터를 Python코드를 이용하여 만들었다.

```python
import random
import sqlalchemy as db
from sqlalchemy import create_engine
import pandas as pd

engine = create_engine("mysql+pymysql://...")

conn = engine.connect()
metadata = db.MetaData()
table = db.Table('SALES_DATA', metadata, autoload_with=engine)

query = db.select(table)

result_proxy = conn.execute(query)
result_set = result_proxy.fetchall()

salesDataOptionId = []
salesDataId = []
optionId = []

idx = 0
for i in range(len(result_set)):
    count = random.randint(7, 10)
    selected = []
    for j in range(count):
        while True:
            if result_set[i][3] == 1:
                selectedNum = random.choice([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 20, 20, 20, 20, 20, 20, 22, 22, 22, 22, 22, 22, 18, 18, 18, 16, 17, 3, 3, 3, 19, 19, 19, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17])
            elif result_set[i][3] == 2:
                selectedNum = random.choice([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 20, 20, 20, 20, 20, 20, 22, 22, 22, 22, 22, 22, 18, 18, 18, 18, 16, 17, 3, 19, 16, 17, 3, 3, 3, 19, 19, 19, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17, 16, 17])

            if selectedNum not in selected:
                selected.append(selectedNum)
                break
        salesDataOptionId.append(idx + 1)
        idx += 1
        salesDataId.append(result_set[i][0])
        optionId.append(selected[j])

df = pd.DataFrame()
df['sales_data_option_id'] = salesDataOptionId
df['sales_data_id'] = salesDataId
df['option_id'] = optionId

pd.set_option('display.max_columns', None)
pd.set_option('display.max_rows', None)

records = df.to_dict(orient='records')

metadata = db.MetaData()
table = db.Table('SALES_DATA_OPTION', metadata, autoload_with=engine)

query = db.insert(table)
values_list = records
result_proxy = conn.execute(query, values_list)
conn.commit()
result_proxy.close()
```

이 코드는 옵션 판매 데이터를 생성하는 Python 코드이다. 랜덤으로 판매 데이터가 생성되기 때문에 모든 옵션이 판매될 확률이 같아지는 문제가 생겨 이를 해결하기 위해 많이 팔릴 것 같은 옵션에 가중치를 두어 판매 데이터를 생성 하도록 하였다.

이후 판매 데이터를 이용해서 구매율을 계산하는 쿼리를 작성하였다.

```sql
UPDATE `OPTION` AS OT
    JOIN (
    SELECT OT.option_id, ROUND(COUNT(SDO.option_id) / (SELECT COUNT(*) FROM SALES_DATA) * 100) AS percent
    FROM SALES_DATA_OPTION AS SDO
    RIGHT JOIN `OPTION` AS OT ON SDO.option_id = OT.option_id
    GROUP BY OT.option_id
    ) AS subquery
ON OT.option_id = subquery.option_id
SET OT.purchase_rate = subquery.percent
```

먼저 옵션 판매 데이터와 옵션 테이블을 Join을 하는데 Right Join을 하는 이유는 판매 데이터 중 하나도 판매되지 않은 옵션에 대해서도 계산하기 위해서 이다.  그리고 옵션id별로 확률을 계산하는데 판매된 특정 옵션의 개수를 총 판매 데이터의 개수로 나누어 확률을 계산하였다.

마지막으로 이 쿼리를 mysql의 event scheduler에 등록하여 매일 새벽 3시에 구매율을 계산하도록 하였다.

```sql
CREATE EVENT update_sell_data
ON SCHEDULE EVERY 1 DAY
STARTS '2023-08-24 18:00:00'
COMMENT '1일 1회 판매량 데이터 최신화'
DO BEGIN
	UPDATE `OPTION` AS OT
    JOIN (
    SELECT OT.option_id, ROUND(COUNT(SDO.option_id) / (SELECT COUNT(*) FROM SALES_DATA) * 100) AS percent
    FROM SALES_DATA_OPTION AS SDO
    RIGHT JOIN `OPTION` AS OT ON SDO.option_id = OT.option_id
    GROUP BY OT.option_id
    ) AS subquery
	ON OT.option_id = subquery.option_id
	SET OT.purchase_rate = subquery.percent
END;
```