# FactChart 운영 인시던트 로그

백엔드(Apps Script + Supabase) 파이프라인에서 실제로 터졌던 장애를 기록해둡니다.
목적: 같은 증상이 또 나타났을 때 "처음부터 다시 진단"하지 않고 바로 원인으로 점프하기 위함.

각 항목은 **증상 → 원인 → 조치 → 재발방지** 순서로 적습니다.

---

## 2026-07-14 — 주가 업데이트 6일간 정지 (트리거 자폭)

**증상**
- 주가 차트가 6일째 전일 날짜로 업데이트 안 됨

**원인**
- `_scheduleAfter('dailyUpdatePrices', 3h)` 호출이, 자기 자신을 이어달리기하려고 만든 임시 트리거가 아니라 **정기 실행용 `dailyUpdatePrices` 트리거 자체를 지우고 덮어쓰는** 효과를 냄. 그 결과 정기 트리거가 사라지면서 다음 날부터 아예 실행이 안 됨

**조치**
- 이어달리기(재시도)용 함수 이름을 `dailyUpdatePrices`와 분리해 `retryDailyPrices`로 새로 만들고, `_scheduleAfter`가 정기 트리거를 건드리지 않도록 수정
- `fixDailyTriggers()`로 정기 트리거 재설치

**재발방지**
- 재시도/이어달리기용 트리거는 정기 실행 함수와 이름을 절대 공유하지 않기

---

## 2026-11-13 ~ 11-25 — 주가 업데이트 11일간 정지 (DAILY_OHLC_CURSOR 좀비)

**증상**
- 웹/앱 차트에서 주가가 11/13 이후로 안 올라옴
- 뉴스·텔레그램·공시는 정상 작동 — 주가 파이프라인만 멈춤
- Apps Script 실행 로그에는 `dailyUpdatePrices`가 매일 정상 시간(오후 2:41)에 실행되고 "완료됨"으로 찍힘, 단 1~2초 만에 끝남
- `fetchDailyPrices` 트리거는 "사용 중지됨" 상태였고, 11일간 단 한 번도 실행 기록이 없었음
- Google Apps Script의 실패 알림 메일도 전혀 오지 않음 (코드가 "정상적으로 스킵"한 것으로 처리돼서 실패로 간주 안 됨)

**원인 (Code.gs)**

`dailyUpdatePrices()`는 매일 도는 진짜 트리거. 내부에서 `fetchDailyPrices()`를 직접 호출하는데,
이미 진행 중인지 판단하는 가드 로직이 두 가지 신호에 의존함:

```javascript
var cursor = props.getProperty('DAILY_OHLC_CURSOR');
var running = ScriptApp.getProjectTriggers().some(function(t){
  return t.getHandlerFunction() === 'fetchDailyPrices';
});
if (cursor || running) {
  Logger.log('▶ 주가 증분 수집이 이미 진행 중 — 재시작 안 함.');
  return;   // ← fetchDailyPrices() 호출 안 하고 바로 종료
}
fetchDailyPrices();
```

11/13에 `fetchDailyPrices` 실행이 (캐치되지 않은 예외 등으로) 비정상 종료되면서:
1. 정상 완료 시에만 지워지는 `DAILY_OHLC_CURSOR` 스크립트 속성이 남아버림
2. 이어달리기용으로 자체 생성했던 `fetchDailyPrices` 트리거는 반복 실패 끝에 비활성화("사용 중지됨")된 채로 트리거 목록에 남음

이후 매일 `dailyUpdatePrices`가 돌 때마다:
- `cursor`가 있으니 "진행 중"으로 판단 → 스킵
- 커서를 지워도(`resetDailyOhlcCursor()`), **비활성화된 `fetchDailyPrices` 트리거가 여전히 목록에 존재**하기 때문에 `running`이 `true`로 판정 → 또 스킵

**즉, 좀비 신호가 두 겹**이었음: 죽은 커서 + 죽었지만 목록엔 남아있는 트리거. 둘 다 "실제로 작업 중"이 아니라 "작업 중이라고 믿게 만드는 흔적"일 뿐인데, 코드가 존재 여부만 보고 실제 동작 여부를 확인하지 않았음.

**조치 (2026-11-25)**
1. `resetDailyOhlcCursor()` 실행 → `DAILY_OHLC_CURSOR` 속성 삭제
2. Apps Script 트리거 메뉴에서 비활성화된 `fetchDailyPrices` 트리거 수동 삭제
3. `dailyUpdatePrices()` 재실행 → 정상적으로 348종목 증분 수집 시작 확인

**재발방지 (적용 예정)**
- `dailyUpdatePrices`의 가드 로직 수정: "트리거가 존재하는가"가 아니라 **비활성화 여부까지 확인**하도록 변경
- 트리거 없이 커서만 남아있으면 "좀비 상태"로 간주하고 **자동으로 커서를 지우고 재시작**하도록 수정 (영구 대기 대신 자가 복구)
- `prices` / `disclosures` / `news` 세 테이블의 최신 데이터 날짜를 매일 점검해서, 기대 범위보다 오래됐으면 GitHub 이슈를 자동 생성하는 헬스체크 워크플로 추가 (`.github/workflows/data-health-check.yml`) — 이번처럼 "조용히 멈춰있는" 상태를 11일씩 방치하지 않기 위함

---

## 2026-12-06 ~ 12-09 — 주가·공시 Supabase 반영 지연 (Spreadsheets 동시 실행 쿼터)

**증상**
- `dailyUpdatePrices`/`fetchDailyPrices`는 매일 정상 완료("완료됨")되는데, 그 뒤 Supabase·GitHub에 실제로 반영하는 마무리 단계가 간헐적으로 실패
- 12/6 `pushToGitHub` 실패, 12/8 `pushPricesToSupabase` 실패, 12/9 `_finishPriceUpdate` 실패 — 날마다 다른 지점에서 끊김
- 자동 헬스체크가 12/9 기준 prices/disclosures 6일 지연으로 이슈 자동 생성

**원인**
- 12/9 실제 에러: `Exception: Too many simultaneous invocations: Spreadsheets at pushPricesToSupabase`
- `pushPricesToSupabase()`가 348종목을 순회하며 스프레드시트에 접근하는 도중, 다른 트리거 실행과 동시에 겹쳐서 Apps Script의 "동시 실행" 쿼터에 걸림. 42/348종목까지는 정상 저장되다가 끊기는 등, 매번 끊기는 지점이 다른 것도 동시성 충돌이라는 설명과 일치
- 트리거 목록에 `pushToGitHub`가 "사용 중지됨"으로 떠 있던 건 별개 현상 — 1회성(`.after(ms)`) 트리거가 한 번 실행되고 나면 정상적으로 표시되는 상태였음(에러 아님)
- 11/13 건과 달리 수집 자체는 멀쩡하고, **Supabase/GitHub로 밀어넣는 마무리 단계만 쿼터 충돌로 죽는** 패턴

**추가로 밝혀진 진짜 원인 2가지 (2026-12-10)**

1. **주가 API 주소 변경** — 공공데이터포털 `금융위원회_주식시세정보`가 V2로 바뀌면서 예전 주소(`.../service/GetStockSecuritiesInfoService/getStockPriceInfo`)가 `NO_OPENAPI_SERVICE_ERROR`(서비스 없거나 폐기됨)를 돌려줌. 활용신청은 2028-09-09까지 승인 상태 그대로였음. `_fetchPublicOhlc()`가 이 응답을 받으면 로그 없이 빈 배열을 돌려줘서, `dailyUpdatePrices`는 매일 "완료됨"으로 찍히는데 시트엔 12/4 이후 데이터가 한 줄도 안 들어왔음
2. **공시 중복으로 Supabase 500** — `이벤트DB` 시트에 같은 (종목, 접수번호) 행이 1,146건 중복돼 있었음. 100건씩 upsert할 때 한 묶음 안에 같은 키가 두 번 들어가면 Postgres가 `21000 ON CONFLICT DO UPDATE command cannot affect row a second time`을 내고 그 묶음 전체가 실패. 12/9 기준 175묶음 중 34묶음 실패 → 최신 공시가 안 올라감. `supabasePost`가 응답 코드만 찍고 본문을 안 남겨서 원인이 안 보였음

**조치 (2026-12-10)**
- `pushPricesToSupabase()`: 종목별 시트 읽기에 쿼터 에러 재시도(3초→6초→9초, 최대 3번) 추가, 그래도 실패하면 예외를 던지지 않고 커서 저장 후 이어달리기
- `STOCK_PRICE_ENDPOINT`를 `https://apis.data.go.kr/1160100/GetStockSecuritiesInfoService_V2/getStockPriceInfo_V2`로 교체 → 수동 실행에서 "+ 삼성전자 3일 추가" 확인
- `_fetchPublicOhlc()`: 응답에 `body`가 없으면 "⚠️ 시세 API 응답 이상" 로그 남기도록 수정
- `supabasePost()`: 응답 코드 300 이상이면 응답 본문 300자를 로그에 남기도록 수정
- `pushDisclosuresToSupabase()`: upsert 전에 (stock_name, rcp_no) 기준으로 중복 제거 → 재실행 결과 500 에러 0건, 헬스체크에서 공시 최신 2026-12-09로 정상화

**재발방지**
- 외부 API가 에러를 주면 반드시 로그에 남긴다. "조용히 0건"이 이번 6일 지연의 핵심이었음
- 헬스체크가 이슈를 올리면 `dailyUpdatePrices` 실행 로그에서 "+ 종목 N일 추가" 줄이 실제로 있는지부터 본다. 없으면 트리거가 아니라 데이터 소스 문제일 가능성이 큼
- `이벤트DB` 시트에 중복이 생기는 경로는 아직 안 찾음. 지금은 저장 직전에 걸러내기만 하는 상태

---

## 2026-12-21 — 앱 홈 화면 빈 화면 ("표시할 공시가 없습니다")

**증상**
- 안드로이드 앱 홈이 "표시할 공시가 없습니다 / 다시 시도"로 뜸. 서버, 웹, 네트워크는 모두 정상
- logcat에 에러 없음. 요청은 성공했는데 결과만 비어 있었음

**원인 (앱 lib/features/home/home_data.dart)**
- 홈은 "공시 후 20거래일 결과"를 보여주려고 45일 넘은 공시가 필요함
- 그런데 최신 공시 1000건을 받은 뒤 앱 안에서 45일 넘은 것만 남기는 구조였음
- 최근 45일 공시가 1,177건으로 늘면서 1000건이 전부 45일 안쪽 → 남는 게 0건. 데이터가 쌓일수록 저절로 풀리지 않음
- 같은 계열의 잠복 버그: 패턴 통계(stats_repository)가 종목 가격을 limit 없이 받는데 Supabase는 1000행에서 에러 없이 자름. 종목당 약 620행이라 2028년쯤 통계가 조용히 비었을 것

**조치**
- 홈: 서버 조회에 date <= 오늘-45일 조건을 걸어 최신순 1000건 (앱 쪽 필터는 안전장치로 유지). "오늘 N건" 배지는 별도 count 조회
- 패턴 통계: 1000행씩 끝까지 이어 받도록 수정
- vc6(1.0.5) 프로덕션 AAB 빌드, factchart/factchart-app 커밋 9ba50c3
- 앱 소스가 PC 한 곳에만 있고 원격 저장소가 없던 상태였음 → 비공개 저장소 factchart/factchart-app으로 백업

**재발방지**
- "최신 N건 받아서 앱에서 날짜로 거르기" 금지. 날짜 조건은 서버 조회에 건다
- Supabase 조회는 1000행 제한이 있으니, 끝까지 받아야 하는 조회는 페이지 단위로 받는다
- 헬스체크에 공개(anon) 키 읽기 확인 추가 (2026-12-21). 다만 앱 화면 로직 문제는 서버 헬스체크로는 못 잡음

---

## 템플릿 (새 항목 추가 시 복사해서 사용)

```markdown
## YYYY-MM-DD — 한 줄 요약

**증상**
-

**원인**
-

**조치**
-

**재발방지**
-
```
