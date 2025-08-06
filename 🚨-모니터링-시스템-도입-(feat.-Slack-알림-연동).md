# 1. 모니터링 시스템 개요

## 1) 목적

시스템 가용성·성능·로그를 통합 관제

## 2) 도입 필요성
- 분산된 로그·메트릭 수집으로 장애 탐지 지연
- 수작업 로그 확인으로 운영 부담 증가

# 2. 모니터링 아키텍처

<img width="800" src="https://github.com/user-attachments/assets/e4116f2d-f9c4-4a87-93f0-81e9311e5711" />

## 1) Spring Actuator
- JVM, 스레드, HTTP 요청·응답, 커넥션 풀 등 애플리케이션 내부 메트릭을 표준 포맷(/actuator/prometheus)으로 노출
- 별도 개발 없이 Prometheus가 바로 수집 가능

## 2) Prometheus
- Pull 방식으로 주기적 시계열 메트릭 수집
- 장애 임계치 설정, 알림(Alertmanager) 지원
- Grafana와의 호환성 최강
- 커스텀 메트릭 추가로 서비스별 지표 확장 가능

## 3) Promtail + Loki
- 애플리케이션 로그를 Push 방식으로 중앙집중화
- 로그 조회 시 LogQL을 통해 메트릭과 연계 검색
- Elasticsearch 대비 운영·유지보수 부담 최소

## 4) Grafana
- 메트릭·로그·알림(Alerts)을 통합 대시보드로 시각화
- 다양한 차트·테이블·지도 위젯 지원
- 템플릿 변수로 서비스/인스턴스별 필터 가능
- Alerting 기능을 내장해 Slack으로 즉시 알림 전송

<br>

# 2. 도입 효과 및 결과

## 1) 기존
- 장애 발생 시 SSH 접속 후 서버별 로그를 수동 확인
- 비정상 트래픽·리소스 과부하 탐지가 지연됨

## 2) 모니터링 시스템 도입 후
- 모니터링 포털에서 실시간 메트릭·로그 동시 조회 가능

<img width="700" src="https://github.com/user-attachments/assets/4b499a6d-79ef-42c5-8c35-303f32c79da8" />

<img width="700" src="https://github.com/user-attachments/assets/8a1b0c6f-43bf-472d-93a0-c78005f7bb7f" />

<img width="700" src="https://github.com/user-attachments/assets/d81923c8-26bc-4182-9572-cc1c1b64b85d" />

<br><br>

- Slack 자동 알림으로 SSH 접속 없이도 이상 징후 즉시 인지

<img width="762" height="657" alt="Screenshot 2025-08-06 at 3 46 34 PM" src="https://github.com/user-attachments/assets/02b04cf9-a9ce-4c6d-b0c7-1db2311eac65" />
