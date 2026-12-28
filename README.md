# TripScript

**해외여행 영수증 기반 지출 관리 및 정산 앱**

충북대학교 정보통신공학부 졸업작품으로 개발한 팀 프로젝트입니다. 해외여행에서 발생하는 여러 통화의 지출, 환율·카드 수수료, 참여자별 품목 부담액을 통합 관리합니다.

이 저장소는 [팀 프로젝트 원본](https://github.com/TripScript-ALL/TripScript)을 Fork한 개인 포트폴리오용 저장소입니다. 아래에는 제가 담당한 Flutter 프론트엔드와 UX 개선 작업을 중심으로 정리했습니다.

## 프로젝트에서 해결한 문제

- 외국어 영수증 입력의 번거로움 → 이미지 인식 결과를 확인하고 수정하는 흐름
- 해외 결제 원화 부담액의 불명확함 → 환율·수수료 계산 내역, 실제 청구액 확인
- 참여자마다 구매한 품목과 수량이 다름 → 품목별 정산 대상 및 수량 배분
- 복잡한 송금 관계 → 원래 부담 내역과 상계 후 정산 결과 표시

## 담당 역할

**Kangmin Heo ([HappySnupy](https://github.com/HappySnupy)) · Flutter 프론트엔드 개발 및 UX 개선**

| 담당 영역 | 구현 및 개선 내용 |
| --- | --- |
| 앱 구조 및 API 연동 | 화면·모델·Provider·서비스 구조 구성, REST API 연동 및 설계 초안 작성 참여 |
| 영수증 등록·편집 | 영수증 상세 입력, 인식 결과 반영, 품목과 금액 수정, 입력 방식 개선 |
| 해외결제 UX | 환율·수수료 계산 내역의 가독성 개선, 현금 결제 입력 단순화 |
| 여행 상세 및 시각화 | 여행별 지출 추이 차트, 영수증 목록 및 원화 금액 표시 개선 |
| 정산 화면 | 참여자별 송금 내역을 확인하기 쉽도록 화면 및 정보 구조 개선 |

## 주요 구현 사례

### 1. 해외결제 금액을 이해할 수 있는 입력 화면

해외결제는 현지 통화 금액과 실제 원화 청구액이 다를 수 있습니다. 환율과 국제브랜드·카드사 수수료를 각각 확인할 수 있도록 결제 정보를 구성하고, 현금 결제에 필요한 입력을 단순화했습니다.

- 카드 결제와 현금 결제에 따라 필요한 입력 항목 표시
- 예상 원화 금액 및 실제 원화 청구액 확인
- 영수증 총액과 품목 합계 비교 및 입력 오류 안내

관련 코드: [영수증 등록·편집 화면](frontend/lib/screens/add_receipt_screen.dart) · [결제 금액 모델](frontend/lib/utils/payment_estimator.dart)

### 2. 영수증과 여행 지출의 가독성 개선

여행의 전체 지출과 영수증 상세 내역을 빠르게 확인할 수 있도록 여행 상세 화면과 지출 차트를 구현·개선했습니다. 원화 기준 총액 및 통화별 지출을 표시하고, 긴 영수증 목록에서도 정산 화면으로 접근하기 쉽게 구성했습니다.

관련 코드: [여행 상세 화면](frontend/lib/screens/trip_detail_screen.dart) · [지출 차트](frontend/lib/widgets/trip_spending_charts.dart) · [일자별 지출 집계](frontend/lib/utils/trip_daily_spending.dart)

### 3. 정산 결과의 확인 흐름 개선

여러 참여자 간 송금 관계를 한꺼번에 표시하면 자신의 부담액을 파악하기 어렵습니다. 현재 사용자 기준으로 보낼 돈, 받을 돈, 다른 참여자 사이의 정산을 구분하여 보여주고, 영수증별 정산 근거와 원래 부담 흐름을 확인할 수 있도록 화면을 구성했습니다.

관련 코드: [정산 화면](frontend/lib/screens/settlement_screen.dart) · [정산 응답 모델](frontend/lib/models/settlement_summary.dart)

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프론트엔드 | Flutter, Dart, Provider, Dio, fl_chart, Kakao SDK |
| 팀 백엔드 | Python, FastAPI, SQLite, Docker Compose |
| 영수증 인식 | Gemini API |
| 운영자 웹 | React, TypeScript, Vite |

앱은 입력·상태 관리·결과 표시를 담당하고, 백엔드는 인증, 데이터 저장, 영수증 인식, 환율 및 수수료 계산, 정산 결과 계산을 담당합니다.

```mermaid
flowchart LR
    A["Flutter 앱"] --> B["FastAPI"]
    B --> C["SQLite"]
    B --> D["Gemini API"]
```

## 실행 및 참고 문서

- [공개용 실행 안내](PUBLIC_SETUP.md)
- [프론트엔드 개발 안내](frontend/README.md)
- [앱 상세 소개](frontend/docs/app_introduction.md)
- [REST API 문서](frontend/docs/rest_api.md)
- [백엔드 개발 안내](backend/README.md)
- [보안 검토 및 배포 전 남은 작업](SECURITY_REVIEW.md)

공개용 소스에는 실제 서버 주소, 비밀키, 사용자 데이터가 포함되지 않습니다. 앱을 실행하려면 공개용 설정 안내에 따라 로컬 백엔드 및 필요한 API 설정을 준비해야 합니다.

## 개선 방향

- 영수증 편집 화면의 입력·분배·계산 로직 분리
- 통화별 반올림, 수량 배분, 실제 청구액 우선 처리 테스트 보강
- 인식 결과 검토부터 정산까지의 사용자 흐름 개선
