# 1. 문제 분석 및 원인 파악

- 기존 구조에서는 모든 조회 요청마다 DB를 직접 호출하는 방식으로 동작
- 특히 상품 목록은 진입 시마다 반복 호출되며 결과적으로 **쿼리 부하 증가 + 응답 지연(latency)** 문제가 발생
- 상품 등록/수정/삭제는 상대적으로 적은 빈도로 발생하지만 조회는 자주 발생하기 때문에 캐싱 적용의 실익이 더 클 것이라고 판단

### 왜 상품 목록 조회에만 캐싱을 적용했을까?

**조회 빈도와 응답 속도 중요도**
- 상품 목록 조회는 **사용자 진입 시 가장 먼저 호출되는 핵심 API**로, 높은 빈도의 호출이 예상되고 이에 대한 응답 속도가 사용자 경험에 직결된다.
- 반면, 리뷰 조회나 판매 내역 조회는 상대적으로 호출 빈도가 낮거나 특정 사용자만 호출한다.

**➡️ 캐시 효율이 가장 높은 엔드포인트가 상품 목록이므로 우선 적용함**

---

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


# 3. 성능 테스트

## 1) 프로젝트 목표 및 환경

- **Concurrent Users**: 최대 100명
- **Ramp-up period**: 10초
- **Test Duration**: 30초
- **Dataset**: 상품 목록 약 5,000개
- **검증 목표**: TPS, 평균 응답 시간, 캐시 히트율 비교

부하 설정 근거
LG U+ 사이트 일일 방문자: 약 25,200명
평균 세션(5분) 동시접속자: (25,200 × 300) ÷ 86,400 ≈ 87.5명
피크 계수(1.52) 적용 시: 135~175명
안정성 검증을 위해 1분 1,000명 환경으로 설정

## 2) 테스트 시나리오
- **Baseline (Pre-Cache)**: 캐시 미적용
- **Optimized (With Cache)**: 캐시 적용

> ※ 동일한 스레드, 요청 빈도, 파라미터 조건으로 비교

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
          <img src="https://github.com/user-attachments/assets/5784f6d6-8b32-40c8-a596-696950da99d9" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/d6ae5067-6225-40b4-9c85-690364a2c8f4" width="500">
        </td>
      </tr>
      <tr>
        <td><strong>PRICE_ASC</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/21008af961ff-4149-aa5e-c92173362ba4" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/c267ccc0-e998-4eef-aff6-3a41fbcfda74" width="500">
        </td>
      </tr>
      <tr>
        <td><strong>AMOUNT_ASC</strong>
        <td>
          <img src="https://github.com/user-attachments/assets/a76bbde1-7be9-42db-bd3e-02db7c90c570" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/15359c98-cecb-45c1-8921-bc7313efcf27" width="500">
        </td>
      </tr>
      <tr>
        <td><strong>AMOUNT_DESC</strong></td>
        <td>
          <img src="https://github.com/user-attachments/assets/63bb81e8-c438-4fa9-8db3-67ad1ac84289" width="500">
        </td>
        <td>
          <img src="https://github.com/user-attachments/assets/2fb979d3-ef94-4afe-826a-6556be224785" width="500">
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



