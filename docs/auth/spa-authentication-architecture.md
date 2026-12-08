# 인증 흐름

## 설계 배경

로그인 사용자를 화면에 표시하는 값과 서버가 요청을 인증하는 근거를 구분했다. 닉네임과 `viewer`는 표시용 상태이므로 이것만으로 요청의 인증이나 권한을 보장할 수 없다.

## 현재 흐름

1. 로그인 성공 시 응답의 액세스 토큰을 `localStorage`에 저장하고 닉네임으로 메모리의 `viewer`를 갱신한다.
2. 앱 시작 시 토큰이 있으면 세션 API를 조회해 `viewer`를 복구한다.
3. 라우트 loader는 토큰의 **존재 여부**로 진입을 분기한다. 이 검사는 서버의 토큰 검증을 대신하지 않는다.
4. 요청 인터셉터가 토큰을 Bearer 헤더에 넣는다. 인증 재시도 함수를 사용하는 요청이 401을 받으면 재발급을 시도하고 원 요청을 한 번 다시 보낸다.
5. 재발급에 성공하면 새 토큰을 저장한다. 동시에 발생한 재발급은 하나의 Promise를 공유한다.

관련 코드: [`bootstrapSession.ts`](../../src/app/bootstrapSession.ts), [`sessionService.ts`](../../src/services/sessionService.ts), [`route.tsx`](../../src/routes/route.tsx), [`apiClient.ts`](../../src/services/apiClient.ts)

## 실패와 한계

- 앱 초기화 중 세션 조회가 실패하면 오류 종류와 관계없이 토큰과 `viewer`를 지운다.
- 재발급 실패도 원인과 관계없이 인증 오류로 변환하고 토큰과 `viewer`를 지운다. 네트워크 오류와 인증 거부를 구분하지 못한다.
- 재시도는 `requestWithAuthRetry`를 사용하는 요청에 한정된다. 페이지의 인증 오류 처리와 로그인 이동은 각 호출 경로에서 확인해야 한다.
- 리프레시 토큰의 실제 서버 저장·검증과 쿠키 속성은 이 저장소만으로 확인할 수 없다.

초기화 방식과 서버 검증 전략을 선택한 배경은 [세션 초기화 전략](../decisions/session-bootstrap-strategy.md), [토큰 검증과 세션 무효화 전략](../decisions/auth-token-validation-strategy.md)을 참고한다.
