# E2E 테스트의 인증 상태

## 문제와 배경

로그인 후 테스트마다 인증을 다시 수행할지, 준비된 브라우저 상태를 재사용할지 검토했다. 과거에는 인증 정보가 앱 메모리에 있어 새 브라우저 컨텍스트에서 해당 상태가 초기화되는 문제가 있었다. 브라우저 저장 상태와 런타임 메모리는 같지 않다.

## 현재 테스트 구성

[`auth.setup.ts`](../../e2e/auth.setup.ts)는 UI에서 로그인한 뒤 Playwright `storageState`를 저장한다. [`playwright.config.ts`](../../playwright.config.ts)는 setup 프로젝트를 먼저 실행하고 Chromium 테스트에서 저장된 상태를 사용한다. 일부 테스트는 [`fixtures/auth.ts`](../../e2e/fixtures/auth.ts)의 UI 로그인과 저장소 정리 함수를 사용한다.

현재 앱은 로컬 스토리지의 액세스 토큰을 사용하고 앱 시작 시 세션을 조회해 `viewer`를 복구한다. 따라서 과거의 메모리 전용 설명을 현재 구조로 취급하지 않는다.

## 확인할 점

Playwright의 `storageState`는 쿠키와 localStorage를 재사용할 수 있지만 앱의 메모리 상태를 그대로 보존하지 않는다. `sessionStorage`는 별도 복원이 필요하다. 저장된 자격 정보가 만료되거나 테스트들이 같은 서버 데이터를 변경할 때도 격리 전략을 확인해야 한다. 자세한 지원 범위는 [Playwright 인증 문서](https://playwright.dev/docs/auth)를 따른다.
