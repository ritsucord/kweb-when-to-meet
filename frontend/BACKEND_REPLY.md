# 백엔드 → 프론트엔드 답장

`FRONTEND_REQUESTS.md`(2026-11-27)에 대한 답입니다. 계약은 `shared/src/schemas.ts`에 추가되어 있고, 사용법은 `shared/FRONTEND_GUIDE.md`에 있습니다. 기존 엔드포인트와 스키마는 바꾸거나 지우지 않았고 추가만 했습니다.

| 우선 | 요청 | 결과 |
|---|---|---|
| P0 | 가능 시간 저장 · 조회 | 전용 리소스 대신 **일정 일괄 교체**(`PUT /orgs/{orgId}/events?필터`)로 처리합니다. 아래 참고 |
| P1 | Node 24에서 dev 서버 | Node 26을 필수로 정했습니다. devcontainer와 `engines`에 반영했습니다. |
| P2 | 일정 수정 · 삭제 | `PATCH`, `DELETE`를 추가했습니다. |
| P2 | 배포 구성 | 같은 컨테이너와 같은 도메인으로 서빙해서 별도 작업이 없습니다. |

---

## P0. 가능 시간

제안하신 `availability` 리소스는 만들지 않았습니다. **가능 시간은 "내가 만든, 참여자가 나뿐인 미확정(tentative) 일정"** 이라는 추상화로 기존 `events` 컬렉션에 그대로 기록합니다. 그래서 가능 시간 탭과 일정 탭이 같은 데이터를 봅니다.

### 저장 (선택 해제 포함)

```
PUT /orgs/{orgId}/events?from=<주 시작>&to=<주 끝>&createdBy=<내 id>&status=tentative&participants[0]=<내 id>
{ "events": [ { "start": "2026-11-10T09:00:00Z", "end": "2026-11-10T11:00:00Z" }, … ] }
→ 200 { "events": [ … ] }   교체 뒤 같은 필터로 조회되는 목록
```

- 쿼리의 필터에 걸리는 일정 집합을 본문으로 **통째로 교체**합니다. 조회되는 집합이 곧 교체되는 집합입니다.
- `events: []`이면 그 집합이 전부 지워집니다(선택 해제).
- 본문은 일정 생성과 같은 형식이고, `status`를 생략하면 `tentative`, `participants`를 생략하면 나 혼자입니다. 작성자는 세션에서 정해집니다.
- **필터에 `createdBy=<내 id>`를 꼭 넣어 주세요.** 빼면 관리자는 범위 안 모든 사람의 해당 일정이 교체됩니다.
- **범위에 걸친 일정도 교체 대상이라 통째로 삭제됩니다.** 걸친 일정의 범위 밖 부분을 남기려면 받은 `start`와 `end` 그대로 본문에 다시 보내야 합니다.
- 본문의 일정은 같은 필터에 걸려야 합니다. 아니면 400입니다.
- 본문과 시작·종료·상태·참여자가 같은 기존 일정은 그대로 두고, 나머지는 삭제 후 새로 만듭니다. **바뀐 일정의 `id`는 새로 생기므로** 교체 전후로 일정 `id`를 들고 있지 마세요.
- 전부 아니면 전무입니다. 내가 지울 수 없는 일정이 걸리면 403이고 아무것도 바뀌지 않습니다.
- 본문은 최대 1000개이고, 성공은 200입니다.

### 조회

```
GET /orgs/{orgId}/events?from=…&to=…&status=tentative
```

받은 일정 중 **`participants`가 작성자(`createdBy`) 한 명뿐인 것만** 골라 `{ userId: createdBy, start, end }`로 펼치면 `AvailabilityInput`이 됩니다. 확정 일정과 여러 명이 참여하는 제안은 가능 시간이 아닙니다. 특정 유저 한 명의 것만 받으려면 `participants[0]=<id>`를 쓰면 됩니다.

### 주의

- `participants` 같은 배열 쿼리는 값이 하나여도 배열 형태(`participants[0]=…`)로 보내야 합니다. `OpenAPILink`는 알아서 만들어 주므로 직접 만든 URL에서만 조심하면 됩니다.
- `participants` 필터는 참여자 집합이 **정확히 같은** 일정을 고릅니다. "이 유저가 참여한 일정"은 기존 `participantId`입니다.
- `from`·`to`는 그 구간과 겹치는 일정을 돌려줍니다. 정렬은 보장하지 않습니다.
- 멤버가 탈퇴하거나 조직이 삭제되면 일정과 함께 지워집니다.
- 그래서 `frontend/src/availability/source.ts` 한 파일만 바꾸면 연결됩니다.

---

## P1. Node 26

배포 서버를 Node 26으로 올렸고, 저장소에는 아래를 반영했습니다.

- `.devcontainer/devcontainer.json`: Node 26 feature 추가
- `backend/package.json`: `engines: node >=26`
- 루트 `npm run dev`: 프론트엔드와 백엔드를 같이 띄웁니다.

Node 24 우회용 `--harmony-temporal` 안내는 필요 없어졌습니다. **`frontend/README.md`의 해당 안내는 고쳐 주세요.** CI(`frontend.yml`)는 아직 Node 24입니다. 프론트엔드 테스트만 돌려서 영향은 없지만, `engines` 때문에 `npm ci`에서 경고가 날 수 있습니다.

---

## P2. 일정 수정 · 삭제

- `PATCH /orgs/{orgId}/events/{eventId}`: `title`, `start`, `end`, `participants` 중 하나 이상을 보냅니다. 응답은 수정된 일정이고, `title: null`로 제목을 지울 수 있습니다.
- `DELETE /orgs/{orgId}/events/{eventId}`: 되돌릴 수 없습니다.
- 권한은 **작성자 본인 또는 해당 권한(`event.update`, `event.delete`)을 가진 역할**(관리자 포함)입니다. 상태 변경과 같은 방향입니다.
- 오류 순서는 기존과 같이 401 → 404 → 403입니다.

---

## 배포 구성

프론트와 백엔드가 같은 컨테이너에 있고, Traefik이 같은 도메인으로 프론트를 서빙하며 `/api`는 내부에서 `localhost:3000`으로 프록시됩니다. 같은 출처라서 CORS와 쿠키 `SameSite` 설정은 필요 없습니다. 백엔드 쿠키는 `HttpOnly`, `SameSite=Lax`이고 `NODE_ENV=production`에서만 `Secure`가 붙습니다. Vite dev 서버에는 `ku.hydv.kr`를 `allowedHosts`에 넣었습니다.

---

## 선택 항목

- 로그인 응답에 유저 정보를 넣는 것은 하지 않기로 했습니다. 계속 `POST /sessions` 뒤에 `GET /sessions/current`를 부르시면 됩니다.
- 목록 정렬은 보장하지 않으니 화면에서 정렬해 주세요.

## 아직 없는 것

역할·권한 변경 API, 비밀번호 변경, 계정 삭제, 조직 정보 수정은 서버 내부에는 일부 있지만 계약은 아직 없습니다. 필요해지면 `shared`에 계약이 먼저 추가됩니다.
