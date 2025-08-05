# 1. 문제 분석 및 원인 파악

- 기존 구조에서는 모든 조회 요청마다 DB를 직접 호출하는 방식으로 동작
- 특히 상품 목록은 진입 시마다 반복 호출되며 결과적으로 **쿼리 부하 증가 + 응답 지연(latency)** 문제가 발생
- 상품 등록/수정/삭제는 상대적으로 적은 빈도로 발생하지만 조회는 자주 발생하기 때문에 캐싱 적용의 실익이 더 클 것이라고 판단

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

<br>


# 3. 성능 테스트

## 1) 프로젝트 목표 및 환경

- **Concurrent Users**: 최대 100명
- **Ramp-up period**: 10초
- **Test Duration**: 30초
- **Dataset**: 상품 목록 약 5,000개
- **검증 목표**: TPS, 평균 응답 시간, 캐시 히트율 비교

## 2) 테스트 시나리오
- **Baseline (Pre-Cache)**: 캐시 미적용
- **Optimized (With Cache)**: 캐시 적용

> ※ 동일한 스레드 수와 요청 빈도로 테스트를 수행하였으며, cursorId는 1부터 5000까지 100씩 증가시키며 페이징 요청이 고르게 분포되도록 구성한 후 CSV에 저장하여 측정

## 3) 결과

### (1) 모바일 데이터

<details>
  <summary style="font-size: 16px; cursor: pointer;"><strong>📊 캐시 적용 전후 성능 비교 결과 보기</strong></summary>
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
| 최신순 | 178 &rarr; 22 **(87.6% 감소)** | 424.5 &rarr; 2982.4 **(602.7% 증가)** |  |
| 가격 낮은순 | 607 &rarr; 26 **(95.7% 감소)** | 133.3 &rarr; 2489.2 **(1767.2% 증가)** |  |
| 데이터양 적은순 | 637 &rarr; 38 **(94.0% 감소)** | 127.9 &rarr; 1572.8 **(1129.7% 증가)** |  |
| 데이터양 많은순 | 593 &rarr; 21 **(96.5% 감소)** | 136.9 &rarr; 3082.3 **(2151.2% 증가)** |  |



