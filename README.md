# 최은준 · Eunjun Choi

**Cellular Modem Software Architect & Engineering Leader**  
삼성전자 System LSI사업부 · CP Framework 그룹장 · [LinkedIn](https://www.linkedin.com/in/eunjun-choi-2633a4172/)

2009년 LTE 모뎀의 패킷 처리 소프트웨어 개발을 시작했습니다. 5G에서는 약 10명의 엔지니어와 함께 모뎀 Layer 2(L2)의 실행 구조를 다시 설계하고 한국과 중국에서 상용화를 담당했습니다. 지금은 약 70명 규모의 조직을 이끌며 모뎀 소프트웨어 개발과 검증에 AI를 적용하고 있습니다.

I design cellular modem software and lead engineering teams at Samsung Electronics. My work spans LTE and 5G protocol stacks, multicore packet processing, hardware–software co-design, and AI-assisted software development and verification.

## 두 가지 설계 결정

### 5G NR에서 여러 코어가 패킷을 동시에 처리하도록 실행 단위를 나눴습니다

초기 5G NR 구현은 LTE의 태스크 구조를 그대로 사용해 여러 코어에 작업을 고르게 나누기 어려웠습니다. L2 팀을 맡아 PDCP, RLC, MAC의 처리 단계를 다시 나누고, 여러 상향·하향 데이터 경로가 동시에 동작하는 파이프라인을 설계하고 구현했습니다. 갤럭시 S10 세대에서 처음 상용화한 이 구조는 후속 갤럭시 S 시리즈로 이어졌습니다.

- **병렬 처리** — LTE에서 4개였던 태스크를 NR에서는 약 10개로 나누고 락을 쓰지 않는 파이프라인을 구현했습니다. 처음에는 각 태스크를 특정 코어에 고정했고, 이후 코어별 부하에 따라 다른 코어로 이동할 수 있도록 스케줄링을 확장했습니다.
- **고속 수신** — 데이터 수신 간격이 짧아지면서 인터럽트가 빈번해졌습니다. 드라이버가 직접 수신 데이터를 확인하는 폴링 방식으로 전환해 인터럽트 처리 부담을 줄였습니다.
- **메모리 관리** — NR에서 RLC 일련번호 범위가 커지자 비트맵 기반 메모리 풀을 설계했습니다. 작은 정적 버퍼를 두고 부족할 때만 힙에서 메모리를 확보했습니다. RLC가 흩어진 메모리 블록을 연속된 버퍼처럼 사용할 수 있도록 클래스를 구현했습니다.
- **하드웨어 오프로딩** — FR2에서 CPU 부하를 줄이기 위해 MAC, RLC, PDCP 헤더 해석을 하드웨어로 옮겼습니다. 소프트웨어가 디스크립터에서 필요한 값을 바로 읽게 해 패킷마다 헤더 필드를 추출하던 비트 연산을 없앴습니다.

### 갤럭시 S24에서 LTE와 NR의 PDCP 구현을 하나로 합쳤습니다

LTE와 NR의 PDCP 모듈이 분리돼 있어 복합적인 RRC 설정을 처리할 때 두 모듈 사이에서 문제가 발생했습니다. LTE PDCP 기능 전체를 NR PDCP 모듈에 통합했습니다. 두 구현에 걸쳐 있던 설정 절차를 한 모듈에서 처리하면서 복합 시나리오를 단순화했습니다.

## 삼성전자 경력

| 기간 | 역할 | 주요 업무 |
| --- | --- | --- |
| 2026.11–현재 | CP Framework 그룹장 | AI를 활용한 현장 오류 분석과 수정 결과 검증, 칩 설계 변경에 따른 소프트웨어 요구사항과 코드 초안 생성 |
| 2024.01–2026.11 | 모뎀 프로토콜 개발 총괄 · Project Leader | 국내 70명 이상을 이끌며 L2, RRC, NAS, 서비스 계층, 위성통신(NTN) 개발과 3GPP 표준 대응 총괄 |
| 2021.12–2024.01 | 2G–5G 모뎀 L2 개발 리더 · Principal Engineer | 국내외 30명 이상을 이끌며 PDCP 통합과 데이터 끊김 분석 주도. 무선 물리 계층부터 TCP까지 원인 추적 |
| 2017.01–2021.07 | 5G NR L2 기술 리더 · Staff Engineer | 멀티코어 L2 설계와 상용화. 2019.08–2021.07 중국에서 5G NSA·SA 상용화, 칩 인증과 프로토콜 적합성 시험 대응 |
| 2015.01–2017.01 | 통신 프레임워크 및 CDMA 개발 | 임베디드 C++ 라이브러리와 통신 프레임워크 설계, CDMA 1x·HRPD L2 개발과 연동 설계 |
| 2011.12–2014.12 | LTE NAS 및 데이터 경로 개발 | 단말 이동성과 데이터 세션 관리, TCP 성능 분석 및 PCIe 드라이버를 포함한 데이터 경로 최적화 |
| 2009.02 입사 | LTE L2 개발 | PDCP, RLC, MAC 및 패킷 헤더 압축(RoHC) 개발 |

## 학력

**고려대학교 · Korea University**  
학사 2000–2007 · 석사 2007–2009 · Computer Science & Wireless Communication

## 제1저자 논문

- **AINA 2007** · [Traffic Flow based EDCF for QoS Enhancement in IEEE 802.11e Wireless LAN](https://doi.org/10.1109/AINA.2007.139)
- **UIC 2007** · [Mobility Driven Vertical Handover for Mobile IPTV Traffic in Hybrid IEEE 802.11e/16e Networks](https://doi.org/10.1007/978-3-540-73549-6_75)
- **ICOIN 2008** · [Distributed Backoff Reservation and Scheduling for Collision Mitigation in IEEE 802.11 WLANs](https://doi.org/10.1109/ICOIN.2008.4472740)

## 공동발명 특허

국내 출원 7건 가운데 2건이 6개 국가 및 지역에서 총 8건의 특허로 등록됐습니다. 아래에는 공개 공보나 등록 기록을 확인한 발명을 정리했습니다.

| 국내 출원 | 발명 | 공개·등록 기록 |
| --- | --- | --- |
| 2010 · 10-2010-0082207 | 여러 컴포넌트 캐리어의 전력 여유 정보(PH)를 전송하기 위한 MAC 헤더 및 제어 요소 형식 | [국내 공개 공보](https://patents.google.com/patent/KR20120057717A/en) · 심사 미청구로 취하 간주 |
| 2018 · 10-2018-0123273 | 이중 접속 환경에서 경로별 왕복 시간에 따라 데이터를 분할해 전송하는 방법 및 장치 | [한국](https://patents.google.com/patent/KR102665409B1/en) · [미국](https://patents.google.com/patent/US11349739B2/en) · [미국 계속출원](https://patentsgazette.uspto.gov/week10/OG/html/1532-2/US12250134-20250311.html) · [대만](https://patents.google.com/patent/TWI825132B/en) · [독일](https://patents.google.com/patent/DE102019115114B4/en) · [중국](https://patents.google.com/patent/CN111065128B/en) · [싱가포르](https://digitalhub.ipos.gov.sg/FAMN/eservice/IP4SG/MN_AdvancedSearch) 10201907824R |
| 2023 · 10-2023-0082672 | 이동통신 환경에서 같은 세션의 TCP ACK를 모아 가장 큰 ACK 번호를 가진 패킷을 선별해 전송하는 기법 | [미국 US12811748B2](https://patentsgazette.uspto.gov/week47/OG/html/1552-4/US12811748-20261124.html) |

_2026년 12월 기준_
