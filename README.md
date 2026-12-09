# 초등학생 통학 안전·안내 서비스 — 팀 저장소

Java 21 · Spring Boot 3.5.6 · Gradle 8.14.3. 가입·로그인, 실제 TMAP 후보, 지원 지역 공공자료 적재, 후보별 근거 분석, 경로 저장·재조회와 안내문 생성이 구현돼 있습니다. 후보 카드에서 근거를 비교하고 경로를 저장한 뒤 길 안내 지도에서 경로선과 안내 지점을 볼 수 있습니다.

## 실행 위치

저장소 루트에서 팀 앱을 실행합니다. 기본 주소는 `http://localhost:8081`이며 개발용 H2 또는 팀 MySQL을 사용합니다. 루트 Compose의 MySQL 포트는 3309입니다. 분리 앱의 이전 구현은 [통합 전 소스](https://github.com/minch05/safe-school-road-team/tree/8a5fe927427195d438d2d5edb7eda1d5f7fa1ff4/apps/should-could)에서 확인할 수 있습니다.

## 팀 앱에 연결한 추가 기능

- 출발·도착 핀을 끌어 위치를 바꿀 수 있습니다. 위치가 바뀌면 이전 후보가 지워지고 새 후보를 조회할 수 있습니다.
- 내 장소의 이름과 좌표를 저장해 출발지나 도착지로 다시 사용합니다. 저장한 경로 상세에서 같은 장소로 다시 등록하거나 삭제할 수 있습니다.
- 동네 안전지도에서 시설·사고 영역을 조회합니다. 범죄주의구간 원본 이미지를 보려면 `SAFEMAP_API_KEY`가 필요합니다.
- 비회원 미리보기는 같은 브라우저에서 하루 3회 제공하며, 같은 탭에서 로그인하면 고른 경로를 이어받습니다.
- 기존 계정·저장 경로 테이블은 같은 이름과 형식을 사용합니다. 번호가 붙은 초기화 SQL로 장소, 조회 횟수, 안내 기록, 가족 관계와 알림 테이블을 추가합니다.
- **가족과 알림**에서 아이 계정을 만들거나 기존 계정을 초대할 수 있습니다. 보호자는 연동된 자녀의 경로를 등록합니다. 자녀가 자신의 저장 경로에서 출발·도착을 기록하면 보호자의 구독 기기에 알림을 보냅니다.
- 브라우저의 홈 화면 설치 기능을 사용할 수 있습니다. **가족과 알림**의 설치·권한 안내를 확인한 뒤 각 기기에서 알림을 켜고 시험 알림을 보내세요. 웹 푸시에는 HTTPS와 `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`가 필요합니다.

## 팀 앱 빠른 실행

```sh
# H2는 .env 없이 실행할 수 있습니다. 외부 키가 필요하면 .env.example을 복사해 설정하세요.
./gradlew test bootJar
./gradlew bootRun --args='--import-crosswalk-sample'
```

브라우저에서 `http://localhost:8081`을 엽니다. `.env`는 실행 폴더에서 선택적으로 읽습니다. `TMAP_APP_KEY`가 없으면 실제 경로를 만들지 않고 오류를 표시합니다. 지도는 네이버가 기본이고, SDK 인증 실패 또는 키 미설정 시 VWorld 보조 지도로 전환합니다. VWorld도 없으면 좌표 입력으로 API 계약만 시험할 수 있습니다. 네이버 지도/검색의 허용 도메인은 공급자 콘솔에서 확인해야 합니다.

`DB_URL`을 설정하지 않으면 재시작 시 사라지는 H2 개발 DB를 사용합니다. 팀 DB 시험에는 `compose.yaml`의 MySQL 8 또는 승인된 별도 MySQL 8을 사용하고, `.env`에 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`를 설정합니다. 루트 Compose는 로컬 3309 포트를 사용합니다. `REMEMBER_ME_KEY`도 배포 전에 고유한 값으로 바꾸세요.

## 주요 API

| 기능 | 메서드/URL | 확인할 것 |
|---|---|---|
| 보안 토큰 | `GET /api/auth/csrf` | POST의 응답 `headerName`/`token` 사용 |
| 회원가입 | `POST /api/auth/signup` | JSON `loginId,password,nickname,age14OrOlder`; 201/400/409, 14세 미만 직접 가입 차단. 생년월일은 받지 않음 |
| 로그인·로그아웃 | `POST /api/auth/login`, `POST /api/auth/logout` | URL form `username,password,remember-me`; 세션/CSRF |
| 세션 | `GET /api/auth/me` | 인증 상태와 로그인 ID |
| 장소 검색 | `GET /api/places/search?q=` | 네이버 기본, VWorld 보조; 결과가 없으면 지도/좌표로 직접 선택 |
| 후보 | `POST /api/routes/candidates` | JSON `{start:{lat,lng},end:{lat,lng}}`; 로그인/CSRF 필요; `candidateId,distanceM,durationSec,line` |
| 후보 근거 | `POST /api/routes/evidence` | `start,end`로 후보별 공공자료 근거 조회 |
| 저장 | `POST /api/routes` | `start,end,candidateId,name`; 201의 `id`·`guideSource` 사용 |
| 저장 경로 | `GET /api/routes`, `/{id}`, `/{id}/line` | 본인 또는 연동 자녀 경로 조회, 다른 계정 404, 오늘 경로선 재요청 |
| 가족 | `GET /api/family`, `POST /api/family/children`, `POST /api/invite/issue·preview·redeem` | 자녀 계정과 초대 관리 |
| 출발·도착 | `POST /api/trips/start`, `POST /api/trips/{id}/arrive` | 연동 자녀의 본인 경로, 중복 요청 방지 |
| 자료 현황 | `GET /api/facilities/status`, `/sample` | 적재된 횡단보도 건수·범위와 중랑구 일부 미리보기 |
| 상태 | `GET /health/setup` | 서버 기동 여부. DB 접속과 외부 API 성공을 보증하지 않음 |

TMAP 옵션 0·4·10을 요청하고 **전체 경로선이 동일할 때만** 후보를 병합합니다. 외부 응답은 `api_cache`에 한국 날짜 기준 **당일만** 보관하며 이전 날짜 데이터는 정시 삭제합니다. `api_usage`에 실제 외부 호출 시도를 기록하므로 당일 캐시 조회는 호출 수를 늘리지 않습니다. 지도선은 서비스의 영구 경로 데이터로 저장하지 않습니다. 백업/제출물에 `api_cache`를 포함하지 마세요.

## 공공자료 범위와 한계

`--import-crosswalk-sample`을 지정한 경우에만 `src/main/resources/sample/crosswalks-jungnang-10.json`을 적재합니다. 원본은 서울시 교통안전시설물 횡단보도 OA-15554 / `trafficSafetyA004AInfo`, 다운로드 날짜는 2026-10-02입니다. 원본 EPSG:5186의 XCRD/YCRD를 WGS84로 변환하고 `source + original_id` 중복을 막습니다. **중랑구 개발용 표본 10건이지 서울 12개 구의 정식 적재가 아닙니다.** 다운로드 날짜는 시설 현장 확인일이 아닙니다. 신호 여부·횡단 안전도·경로 주변 전체 시설 수를 이 표본으로 판정하지 않습니다.

지원 12개 구 자료는 `--import-supported-data`로 적재합니다. 종류별 부족 자료와 신호 추정·미확인은 근거 응답에서 구분합니다.

## 검증 상태

`./gradlew test bootJar`와 JavaScript 문법 확인을 수행합니다. AWS에 배포한 HTTPS 환경에서 경로 탐색·저장, 내 장소, 비회원 미리보기, AI 안내문, 가족 초대·연동, 출발/도착 알림을 시험 계정으로 교차 테스트했습니다. 테스트 케이스 8개 중 6개 통과, AI 안내문 전환 1개 판정 보류, 보호자 기기 푸시 실제 수신 1개 미실시입니다. 자세한 결과는 RGN7 테스트 계획·결과서에 정리했습니다.

현재 운영 서버(https://13.211.96.100)는 개발 저장소 [minch05/safe-school-road](https://github.com/minch05/safe-school-road)에서 빌드한 버전으로, 2026-12-02에 배포했습니다. 배포 후 자동 테스트 260개 중 258개가 통과했고(실제 AI를 호출하는 2개는 기본으로 건너뜀), 운영 사이트에서 가입·로그인, 경로 비교·저장·길 안내, 아이 계정·초대 코드 연동, 탈퇴까지 다시 확인했습니다.

## Git·Jira

`.env`와 DB 설정은 팀 앱의 실행 폴더에서 관리합니다. `.env`, 키, 개발 DB, TMAP 캐시 응답, 사용자 위치는 Git에 올리지 않습니다.

## AI 안내문과 HTTPS 운영 설정

`GUIDE_AI_ENABLED=true`와 `GROQ_API_KEY`를 설정하면 경로를 저장할 때 Groq 안내문을 요청합니다.
기본 모델은 `openai/gpt-oss-20b`이며 `GUIDE_AI_MODEL`로 지정합니다.
보내는 입력은 순번·시설 종류·그 지점 이름·선정 이유·신호 상태·마지막 여부·기본 문장입니다.
응답의 개수·순번·장소·신호·횡단 행동·방향·안전 단정 표현을 검사합니다.
요청 연결은 3초, 응답 읽기는 8초까지 기다리며 자동 재호출은 하지 않습니다.
키 없음·호출 비활성·오류·시간 초과·검증 실패 시 기본 문장으로 저장합니다.
저장 응답과 상세의 `guideSource`는 실제 저장 문장에 맞춰 `AI` 또는 `TEMPLATE`가 됩니다.

기본 실행은 로컬 개발용 HTTP입니다. 운영에서는 `prod` 프로필과 전용 MySQL 연결,
충분히 긴 고유한 `REMEMBER_ME_KEY`를 사용합니다.
`prod`는 DB 접속 환경변수와 자동 로그인 키를 필수로 요구하고 세션 쿠키에 Secure를 설정합니다.
HTTPS를 앱에서 직접 제공할 때는 서비스 도메인에 발급한 PKCS12 인증서 파일과 비밀번호를
`TLS_KEY_STORE`·`TLS_KEY_STORE_PASSWORD`로 지정하고 `prod,https`를 함께 사용합니다.
인증서와 환경 파일은 저장소 밖에 보관합니다.

```sh
java -jar build/libs/safe-school-road-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod,https
```

`SERVER_ADDRESS` 기본값은 `127.0.0.1`입니다. 배포할 서버의 수신 주소와 실제 HTTPS 포트는
배포 환경에서 `SERVER_ADDRESS`·`PORT`로 지정합니다.
인증서가 서비스 도메인과 맞는지, 지도 제공자의 허용 도메인이 등록됐는지 확인합니다.
최초 시험 DB는 `--import-supported-data`로 적재합니다.
실제 도메인 배포와 휴대폰 위치 허용·거부 결과는 별도로 확인해야 합니다.

## 사용 데이터·오픈소스 출처

### 공공데이터

| 구분 | 자료명 | 제공처 | 내려받은 날짜 |
|---|---|---|---|
| 횡단보도 | 서울시 교통안전시설물 횡단보도 (OA-15554) | 서울 열린데이터광장 | 2026-10-02 |
| 학교 위치 | 전국초중등학교위치표준데이터 | 공공데이터포털 | 2026-10-09 |
| 어린이보호구역 | 전국어린이보호구역표준데이터 | 공공데이터포털 | 2026-09-18 |
| CCTV | 서울특별시 CCTV정보 | 공공데이터포털 | 2026-09-16 |
| 안전비상벨 | 안전비상벨위치정보 | 공공데이터포털 | 2026-09-18 |
| 보안등 | 전국보안등정보표준데이터 | 공공데이터포털 | 2026-09-18 |
| 사고다발지역 | 도로교통공단 보행자 사고다발지역 (B552061, 2023년 사고 기준) | 공공데이터포털 | — |
| 범죄주의구간 | 생활안전지도 오픈API (IF_0087) | 행정안전부 생활안전지도 | 실시간 조회 |

공공데이터포털·서울 열린데이터광장 자료는 각 제공처의 이용허락범위(공공누리 등)에 따라 사용했으며, 원본 출처를 위와 같이 표기합니다.

### 외부 API

- TMAP 보행자 경로 API — SK플래닛(TMAP 모빌리티)
- 네이버 지도·지역 검색 API — NAVER Cloud Platform / NAVER Developers
- VWorld 배경지도·지오코더 API — 국토교통부 공간정보 오픈플랫폼
- Groq API — AI 안내문 생성. 이 저장소 기본 모델은 `openai/gpt-oss-20b`이고, 운영 서버는 `qwen/qwen3.8-27b` → `openai/gpt-oss-120b` 순서로 호출합니다.
- Google Gemini API — Groq 한도에 닿았을 때 쓰는 예비 AI

각 API는 제공처의 이용약관에 따라 발급받은 키로 호출하며, 키는 저장소에 포함하지 않습니다.

### 오픈소스

| 라이브러리 | 용도 | 라이선스 |
|---|---|---|
| Spring Boot 3.5 (Web, JDBC, Security, Validation) | 웹 서버 | Apache-2.0 |
| Leaflet 1.9.4 | 보조 지도 표시 | BSD-2-Clause |
| web-push (nl.martijndwars) 5.1.2 | 웹 푸시 발송 | MIT |
| jose4j 0.9.6 | 웹 푸시 서명 | Apache-2.0 |
| Bouncy Castle (bcprov-jdk18on) 1.83 | 암호화 | MIT (Bouncy Castle License) |
| Apache HttpClient 4.5.14 | HTTP 호출 | Apache-2.0 |
| MySQL Connector/J | DB 연결 | GPL-2.0 (Universal FOSS Exception) |
| H2 Database | 개발용 DB | MPL-2.0 / EPL-1.0 |

