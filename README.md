# TripScript

**해외여행의 영수증, 환율, 카드 수수료와 품목별 부담액을 한곳에서 관리하는 여행 정산 앱**

영수증에 적힌 현지 금액과 실제 원화 부담액은 다를 수 있습니다. 같은 영수증 안에서도 참여자마다 구매한 품목과 수량이 다릅니다. TripScript는 영수증 인식부터 결제 금액 확인, 품목별 배분, 참여자 간 정산까지 하나의 흐름으로 연결합니다.

[앱 상세 소개](frontend/docs/app_introduction.md) · [기술 구현 포인트](docs/technical_highlights.md) · [공개용 실행 안내](PUBLIC_SETUP.md)

## 해결하려는 문제

| 여행 정산에서 생기는 문제 | TripScript의 접근 |
| --- | --- |
| 외국어 영수증의 품목을 일일이 입력해야 함 | 이미지 인식으로 초안을 만들고 사용자가 확인·수정 |
| 다중 통화와 카드 수수료 때문에 원화 부담액이 불명확함 | 카드·현금별 환산 기준과 계산 내역 표시, 실제 원화 청구액 우선 반영 |
| 모든 품목을 같은 비율로 나누기 어려움 | 품목별 정산 대상과 참여자별 수량 배분 |
| 최종 송금액만으로는 계산 근거를 확인하기 어려움 | 원래 영수증별 부담 흐름, 최종 상계 결과, 영수증별 계산 근거 제공 |

## 주요 기능

- **여행 관리:** 여행 기간·방문 국가·대표 이미지 등록, 초대 코드로 참여, 대표자·참여자 권한 구분
- **영수증 인식과 편집:** Gemini 기반 상호명·날짜·통화·금액·품목 초안 생성, 총액과 품목 합계 비교, 수동 수정
- **해외결제 금액 확인:** 카드 프로필별 수수료, 환율 기준과 출처, 현금 환전 환율, 실제 청구액 반영
- **품목별 분배:** 균등 배분과 참여자별 수량 입력
- **정산과 공유:** 원래 흐름·최종 상계 전환, 내가 보낼 돈·받을 돈·다른 참여자 간 정산 구분, 카카오톡 공유·문구 복사
- **앱 사용성:** 통화별 지출 및 원화 총액, 지출 추이 차트, 라이트·다크 테마

## 사용 흐름

1. 카카오 로그인 후 프로필을 설정하고 여행을 만들거나 초대 코드로 참여합니다.
2. 영수증을 촬영하거나 이미지로 등록해 인식 초안을 받습니다.
3. 품목과 총액을 검토하고 결제수단, 환율·수수료, 실제 청구액을 확인합니다.
4. 각 품목의 정산 대상과 부담 수량을 지정합니다.
5. 정산 화면에서 송금 관계와 영수증별 근거를 확인하고 정산 내용을 공유합니다.

## 기술 구성

| 영역 | 기술과 역할 |
| --- | --- |
| 모바일 앱 | Flutter · Dart · Provider · Dio · fl_chart · Kakao SDK |
| API 서버 | Python · FastAPI · SQLite, 사용자·여행·영수증·결제 계산·정산 API |
| 영수증 인식 | 백엔드에서 Gemini 호출, 인식 결과 구조화 및 검증 |
| 보조 AI 기능 | Ollama 기반 카드 상품 수수료 리서치, 대체 영수증 인식 관련 구현 |
| 운영자 웹 | React · TypeScript · Vite |
| 실행 환경 | Docker Compose, 선택적 외부 접속 터널 |

앱은 입력과 결과 확인을 담당하고, 백엔드는 데이터 저장·환율·수수료·정산 계산을 담당합니다. Gemini 비밀키는 백엔드에서 관리합니다. 핵심 데이터 저장소는 SQLite이며, Compose의 Redis는 확장을 위한 구성입니다.

## 코드에서 확인할 구현 포인트

| 주제 | 구현 위치 |
| --- | --- |
| 영수증 인식·편집, 합계 검증, 결제 예상액 갱신 | [add_receipt_screen.dart](frontend/lib/screens/add_receipt_screen.dart) |
| API 통신과 영수증·정산 요청 | [rest_api_service.dart](frontend/lib/services/rest_api_service.dart) |
| 여행·영수증 상태 관리 | [trip_provider.dart](frontend/lib/providers/trip_provider.dart) |
| 원래 흐름·최종 상계 및 정산 근거 표시 | [settlement_screen.dart](frontend/lib/screens/settlement_screen.dart) |
| 결제 금액 모델과 로컬 보조 계산 | [payment_estimator.dart](frontend/lib/utils/payment_estimator.dart) |
| 서버 API와 계산 처리 | [v1.py](backend/app/api/routes/v1.py) |
| 서버 영수증 인식 파이프라인 | [receipt_recognition.py](backend/app/services/receipt_recognition.py) |

구현의 선택 이유와 확인할 동작은 [기술 구현 포인트](docs/technical_highlights.md)에 정리했습니다.

## 실행

이 저장소는 Flutter 프론트엔드와 FastAPI 백엔드를 함께 공개한 사본입니다. 로컬 실행에는 각 환경 설정과 필요한 외부 서비스 키가 필요합니다.

1. [공개용 실행 안내](PUBLIC_SETUP.md)에 따라 백엔드 환경 변수와 앱 설정을 준비합니다.
2. 백엔드를 실행하고 `/health` 응답을 확인합니다.
3. `frontend/`에서 의존성을 설치하고 앱을 실행합니다.

```bash
cd frontend
flutter pub get
flutter run --dart-define-from-file=config/app.local.json
```

Android 에뮬레이터에서 PC 백엔드에 접근할 때는 `API_BASE_URL=http://10.0.2.2:8000/api/v1`을 사용합니다. 실기기, 카카오 로그인, APK 빌드 설정은 공개용 실행 안내를 참고하세요.

## 현재 범위와 개선 과제

- 결제 예상액은 카드사의 실제 매입일·환율·상품 정책에 따라 청구액과 다를 수 있습니다. 실제 원화 청구액을 입력하면 그 값을 우선 반영합니다.
- 영수증 인식 결과는 사용자가 검토하는 초안입니다. 외부 API의 응답 품질과 쿼터에 영향을 받습니다.
- 카드 상품 수수료 리서치 결과에는 별도 검증이 필요하며, 대표 정책과 상품별 예외 데이터를 확장할 여지가 있습니다.
- 영수증 편집 화면과 서버 API 모듈에 집중된 로직 분리, 금액 계산·품목 배분 테스트 보강이 개선 과제입니다.
- 이미지 보관기간과 삭제 정책 등 운영 전 남은 항목은 [보안 검토 문서](SECURITY_REVIEW.md)에 정리되어 있습니다.

## 문서

- [앱 상세 소개](frontend/docs/app_introduction.md)
- [기술 구현 포인트](docs/technical_highlights.md)
- [공개용 설정 및 실행](PUBLIC_SETUP.md)
- [프론트엔드 개발 안내](frontend/README.md)
- [백엔드 개발 안내](backend/README.md)
- [REST API 메모](frontend/docs/rest_api.md)
- [DB 스키마](backend/docs/database_schema.md)
- [보안 검토와 배포 전 남은 작업](SECURITY_REVIEW.md)

실행·인증 설정은 `PUBLIC_SETUP.md`를 우선합니다. 실제 서버 주소, 비밀키, 사용자 DB와 업로드 파일은 이 공개 저장소에 포함하지 않습니다.
