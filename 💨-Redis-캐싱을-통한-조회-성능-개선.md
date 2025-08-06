# 1. 문제 분석 및 원인 파악

- 기존 구조에서는 모든 조회 요청마다 DB를 직접 호출하는 방식으로 동작
- 특히 상품 목록은 **사용자 진입 시마다 반복적으로 호출**되며 결과적으로 다음 문제가 발생
  - **DB 쿼리 부하 증가**
  - **응답 지연(Latency)**

- 실사용자 테스트 당시 약 **70명의 사용자**, **50개의 상품 게시물**이 존재하던 상황에서 모바일 데이터 상품과 와이파이 상품 각각 최대 **780ms, 2.39s 의 응답 지연**이 발생
  
  &rarr; 따라서 해당 구간이 병목 구간임을 확인

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; text-align: center;">
    <thead>
      <tr>
        <th>모바일 데이터 상품 최대 응답 시간</th>
        <th>와이파이 상품 최대 응답 시간</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <img src="https://github.com/user-attachments/assets/9e4efafc-3f76-46b4-8fd9-de13dcf99d19" width="800">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/b053de0e-48d3-4f66-8aa7-403e2bfe560a" width="800">
        </td>
      </tr>
    </tbody>
  </table>

- 반면 상품의 **등록/수정/삭제 요청은 빈도가 낮고**, **조회는 빈도가 압도적으로 높아** 캐싱 적용 시 이점이 뚜렷할 것으로 판단

- 이에 따라, **정렬 조건 및 페이징 커서(cursorId)** 기반으로 반복되는 **조회 API 응답 캐싱 전략**을 적용하기로 결정

### 왜 상품 목록 조회에만 캐싱을 적용했을까?

**조회 빈도와 응답 속도 중요도**
- 상품 목록 조회는 **사용자 진입 시 가장 먼저 호출되는 핵심 API**로, 높은 빈도의 호출이 예상되고 이에 대한 응답 속도가 사용자 경험에 직결된다.
- 반면, 리뷰 조회나 판매 내역 조회는 상대적으로 호출 빈도가 낮거나 특정 사용자만 호출한다.

**➡️ 캐시 효율이 가장 높은 엔드포인트가 상품 목록이므로 우선 적용함**

<br>

# 2. 개선 전략 및 실행 과정

## 1) Cache-Aside (Look-Aside) 패턴 도입
- Spring의 `@Cacheable`과 `@CacheEvict` 어노테이션을 활용

```java
@Cacheable(
	value = "mobileDataByCursor",
	key = "'cursor=' + #cursorId + ':sort=' + #productSortOption"
)
```

- 캐시 무효화 정책은 요금제 생성, 수정, 삭제 시 전체 캐시 제거하여 데이터의 일관성 확보
```java
@CacheEvict(
	value = "mobileDataByCursor",
	allEntries = true
)
```

## 2) Redis TTL

조회 빈도, 데이터 특성에 맞춰 캐시 유지 시간 설정
- 예) 기본 TTL 30분, 거리 정렬 전용 캐시만 5분

<br>

# 3. 성능 테스트

## 1) 프로젝트 목표 및 환경

- **Concurrent Users**: 최대 100명
- **Ramp-up period**: 30초
- **Test Duration**: 60초
- **Dataset**: 상품 목록 약 5,000개
- **측정 지표**: TPS, 평균 응답 시간, 캐시 히트율 비교

## 2) 테스트 시나리오
- **Baseline (Pre-Cache)**: 캐시 미적용
- **Optimized (With Cache)**: 캐시 적용

> ※ 동일한 스레드 수와 요청 빈도로 테스트를 수행하였으며, cursorId는 1부터 5000까지 100씩 증가시키며 페이징 요청이 고르게 분포되도록 구성한 후 CSV에 저장하여 측정

## 3) 결과

### (1) 모바일 데이터

<br>
<details>
  <summary><strong>📊 캐시 적용 전후 성능 비교 결과 보기</strong></summary>
  <br />
  <table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; text-align: center;">
    <thead>
      <tr>
        <th>정렬 조건</th>
        <th>캐시 적용 전</th>
        <th>캐시 적용 후</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>RECENT</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/5808a7af-0f6e-453e-aab3-ec3bf772ed98" width="500">
        </td>
        <td>
         <img src="https://github.com/user-attachments/assets/ade7049f-b50d-45a0-9e6d-90ca9d28b598" width="500">
        </td>
      </tr>
      <tr>
        <td><strong>PRICE_ASC</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/8a5ad36a-4681-4008-a526-49793e236755" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/8c8aced0-d285-4297-88a5-32787ecc9373" width="500">
        </td>
      </tr>
      <tr>
        <td><strong>AMOUNT_ASC</strong>
        <td>
          <img src="https://github.com/user-attachments/assets/0705e4fe-522f-4861-af66-5febd163d01b" width="500"/>
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/a62ce01a-9348-411c-9602-5dceb384dc2f" width="500"/>
        </td>
      </tr>
      <tr>
        <td><strong>AMOUNT_DESC</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/c292707f-49cd-41c1-8fb2-e0d50cd4b42b" width="500">
        </td>
        <td>
         <img src="https://github.com/user-attachments/assets/70cf9bd8-d15d-4cc3-b867-b775678b5c94" width="500">
        </td>
      </tr>
    </tbody>
  </table>
</details>

| 정렬 조건 | 평균 응답 시간 | TPS | 캐시 히트율 |
|---|---|---|---|
| 최신순 | 43 → 5 **(88.37%↓)** | 289.3 → 337.5 **(16.67%↑)** | 99.50% |
| 가격 낮은순 | 98 → 12 **(87.76%↓)** | 241.6 → 310.4 **(28.47%↑)** | 99.46%  |
| 데이터양 적은순 | 127 → 8 **(93.70%↓)** | 219.7 → 327.3 **(49.00%↑)** | 99.49% |
| 데이터양 많은순 | 144 → 6 **(95.83%↓)** | 210.1 → 329.9 **(57.01%↑)** | 99.49% |

### (2) 와이파이

<br>
<details>
  <summary><strong>📊 캐시 적용 전후 성능 비교 결과 보기</strong></summary>
  <br />
  <table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; text-align: center;">
    <thead>
      <tr>
        <th>정렬 조건</th>
        <th>캐시 적용 전</th>
        <th>캐시 적용 후</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>PRICE_ASC</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/81ffab56-c02b-48a2-be6a-92d8cd24fe36" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/3c4803c5-71a7-458b-8dff-aa59ff80f075" width="500">
        </td>
      </tr>
    </tbody>
  </table>
</details>

| 정렬 조건 | 평균 응답 시간 | TPS | 캐시 히트율 |
|---|---|---|---|
| 가격 낮은순 | 98 → 12 **(87.76%↓)** | 241.6 → 310.4 **(28.47%↑)** | 99.47%  |

<br>

# 4. 거리 정렬(Wi-Fi) 추가 개선 방안

## 1) 문제 분석 및 원인 파악
- 실사용자를 받았을 때 와이파이 상품 목록 조회에서 2초 응답 지연
- 거리 기준 오름차순 정렬 결과는 사용자의 위도/경도에 따라 거리를 매번 계산하기 때문에 응답 시간이 지연된 것으로 추정
- 거리 기준 오름차순 정렬 결과는 사용자의 위도/경도에 따라 매번 달라지기 때문에 일반적인 의미에서의 캐싱(“모든 사용자에 대해 한 번만 계산 후 계속 재사용”)은 읽기 비용(네트워크+메모리 접근)조차 더 크거나 같을 수 있다고 판단

## 2) 도입 고려 방안

### (1) 개별 사용자 위치 기반 캐싱
- 매 요청이 완전히 새로운 위치라 하더라도 “동일 사용자” 정도의 짧은 시간(10~30초) 내 재요청을 대비해 캐시해두고 TTL이 지나면 자동 만료되도록 설정.

### (2) GIS 활용
- MySQL GIS, PostGIS 등으로 거리 계산 성능 최적화

### (3) 영역(타일) 기반 캐싱
- 전체 지도를 일정 크기의 그리드(예: 1km×1km)로 나눠 각 격자(tile)에 대해 대표 위치(센터)로 계산된 정렬 결과만 캐싱
- 사용자가 같은 타일 내에 있으면 캐시를 활용하고 타일을 벗어나면 새로 계산

&rarr; 현재는 시간적 요소를 고려하여 1번을 우선 적용

## 3) 결과

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; text-align: center;">
    <thead>
      <tr>
        <th>캐싱 적용 전</th>
        <th>캐싱 적용 후</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <img src="https://github.com/user-attachments/assets/493b095e-79ef-493a-b9ed-212432bde8d1" width="800">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/1edbf21b-1a35-45a6-98f6-cb35a33083f7" width="800">
        </td>
      </tr>
    </tbody>
  </table>

<br>

> **평균 응답 시간 96.62%** 및 **TPS 200.8%** 개선 확인

<br>

# 5. 결론
- 캐시 적용으로 응답 지연 대폭 감소, TPS 증가, 높은 캐시 히트율 확보
- 와이파이 거리 정렬 부분도 사용자별 캐싱으로 성능 개선 가능
- 향후 GIS 도입을 통해 추가 최적화 예정
