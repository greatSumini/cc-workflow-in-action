# 30분만에 나만의 Claude MCP 서버 만들기: 네이버 증권 크롤러 실전 예제

**Target Audience**: 백엔드 개발자, AI 에이전트 개발에 관심 있는 풀스택 개발자, Claude Code 사용자
**Goal**: MCP(Model Context Protocol) 서버를 처음부터 배포까지 직접 만들어보며 실전 개발 프로세스 습득
**Estimated Length**: 3,500-4,000자
**Tone**: 실용적이고 친근한 튜토리얼 톤

---

## Hook/Introduction

- Opening hook: "Claude에게 '네이버 증권에서 인기 종목 가져와줘'라고 말하면 실시간 데이터를 크롤링해서 보고서로 만들어줍니다. 이게 가능한 이유는? 직접 만든 MCP 서버 덕분입니다."
- Problem statement: MCP는 강력하지만 공식 문서만으로는 실제 개발이 막막함. 프로젝트 설계부터 배포, npm 퍼블리싱까지 전체 과정을 경험해본 자료가 부족함.
- Promise: 이 글을 따라하면 네이버 증권 크롤러 MCP 서버를 처음부터 끝까지 만들고, Railway에 배포하고, npm에 퍼블리싱까지 완료할 수 있습니다. 실제 동작하는 코드와 함께 흔히 겪는 문제와 해결법을 다룹니다.

## Section 1: MCP 프로젝트 설계 - 네이버 증권 크롤러 기획

- Main point: MCP 개발의 첫 단계는 "무엇을 크롤링할지" 명확히 정의하는 것
- Supporting evidence:
  - 네이버 증권은 서버 사이드 렌더링(SSR)되어 있어 크롤링에 적합
  - `view-source:` 프리픽스로 실제 HTML 확인 가능
- Example:
  ```
  목표 기능 2가지:
  1. 특정 종목 코드로 상세 정보 크롤링 (예: 005930 - 삼성전자)
  2. 인기 종목 TOP 30 목록 자동 수집
  ```
- Key insight from transcript: "서버 사이드 렌더링된 HTML의 내용을 어떻게 볼 수 있냐면 이렇게 볼 수 있거든요. 여기에 view-source: 하고 콜론 하면은 이렇게 나와요. 크롤링을 하면은 여기에 있는 정보를 긁을 수 있어요."
- Transition: 기획이 완료되었으니 이제 기본 크롤러부터 만들어봅시다.

## Section 2: TypeScript + Axios + Cheerio로 기본 크롤러 구현

- Main point: MCP로 변환하기 전에 먼저 단순 HTTP 크롤러를 완성하는 것이 핵심
- Code example plan:
  ```typescript
  // 프로젝트 셋업 프롬프트 예시
  Node.js 기반 크롤러를 만들 것입니다.
  - Axios와 Cheerio를 사용한다
  - TypeScript를 사용한다
  - E2E 테스트를 지원한다
  - pnpm을 사용한다
  - 체크, 린트, 테스트, 빌드 명령어를 지원한다
  ```
- Supporting evidence:
  - Claude Code에게 프로젝트 구조 설계부터 구현까지 단계적으로 요청
  - .gitignore 설정의 중요성: node_modules, dist 등 빌드 결과물 제외
- Practical tip from transcript:
  - HTML 구조 분석을 AI Studio에서 먼저 수행 ("RN HTML의 내용을 구조화하고 이를 크롤러 코드로 추출하기 위한 코드도 작성하세요")
  - 시니어 개발자 페르소나로 코드 리뷰 받기 ("당신은 시니어 데이터 엔지니어이며 크롤링 전문가입니다. 주니어 개발의 크롤링 코드를 보고 엄격히 피드백 후 개선하세요")
- Common issue: 한글 인코딩 깨짐 문제 - 테스트를 통해 검증 필수
- Transition: HTTP 크롤러가 완성되었으니 이제 MCP 서버로 변환해봅시다.

## Section 3: HTTP 서버를 MCP 서버로 변환하기

- Main point: 기존 크롤러 로직을 MCP Tool 형식으로 래핑하는 과정
- Supporting evidence:
  - 참조할 MCP 서버 코드가 있으면 변환이 훨씬 쉬움
  - server.ts 파일을 만들고 기존 HTTP 서버는 별도 명령어로 분리 (npm start:http)
- Code example idea:
  ```typescript
  // MCP 변환 프롬프트
  다음은 다른 MCP 서버의 server.ts를 참고하여
  동일한 파일을 만들고 해당 파일이 실행되도록 하라.
  bin/mcp에도 등록하라.

  개별 종목 크롤링과 인기 종목 목록 두 가지를
  Tool로서 제공하면 된다.
  ```
- Key features to implement:
  1. 개별 종목 크롤링 Tool (`crawl-stock`)
  2. 인기 종목 TOP 30 리스트 Tool (`get-top-stocks`)
- Testing approach: Claude Code나 Cursor에서 MCP 연동 후 실제로 "네이버 증권 기준 인기 종목들 정보 가져가줘" 명령 테스트
- Transition: 로컬에서 동작 확인했으니 이제 세상에 공개해봅시다.

## Section 4: Railway 배포 & npm 퍼블리싱

- Main point: MCP 서버를 실제 프로덕션 환경에 배포하고 패키지로 공유하기
- Railway 배포 단계:
  1. GitHub 레포지토리 생성 및 코드 푸시
  2. Railway에서 Discord/GitHub 로그인
  3. 레포지토리 연결
  4. 빌드 설정 조정:
     - Build Command: `pnpm build` (npm 아님!)
     - Start Command: `pnpm start:http`
     - Region: Singapore
  5. 자동 배포 완료 - 이후 git push만 하면 자동으로 재배포
- npm 퍼블리싱:
  ```bash
  # 프롬프트 예시
  이 패키지를 npm의 public으로 배포할 것이다.
  필요한 사전 작업 리스트업한 뒤 전부 수행하고
  npm publishing까지 전부 진행하라.
  ```
- Key insights from transcript:
  - "레일웨이는 Vercel 같은 느낌이에요. 워낙 쉽습니다. 배포 자동화부터 해 가지고 배포 로그도 다 볼 수 있고..."
  - 패키지명 중복 체크 중요 (닉네임이 겹치면 못 씀)
  - 버전은 0.0.0으로 시작 (테스트 단계)
- Common error handling: Railway 배포 실패 시 로그 확인하여 디버깅 프롬프트 작성
- Transition: 배포까지 완료했으니 실제로 사용해봅시다.

## Section 5: 실전 활용 - Claude/Cursor에서 MCP 사용하기

- Main point: 배포한 MCP 서버를 AI 도구에 연동하여 실제 업무에 활용
- Cursor 연동 예시:
  ```
  사용자: "네이버 파이낸스 MCP 써서 지금 인기 있는 주식들 정보를
         전부 가져오고 보고서로 만들어 줘"

  결과: 실시간 크롤링 → 데이터 정리 → 보고서 자동 생성
  ```
- Real example from transcript:
  - "카카오 지금 시가 총액이야. 오, 오, 꽤 쓸만해 보이는데요."
  - MCP가 실시간으로 데이터를 가져와 분석 가능
- Use cases:
  1. 매일 아침 인기 종목 브리핑 자동화
  2. 특정 종목 모니터링 및 알림
  3. 투자 포트폴리오 분석 리포트 생성
- Transition: 이제 여러분만의 MCP를 만들어볼 차례입니다.

## Practical Takeaways

1. **단계별 접근**: MCP로 바로 시작하지 말고 HTTP 크롤러 → MCP 변환 순서로
2. **AI 활용 전략**:
   - HTML 구조 분석은 AI Studio (큰 컨텍스트)
   - 코드 리뷰는 시니어 페르소나 활용
   - 에러 발생 시 로그 전체를 붙여서 디버깅 요청
3. **배포 자동화**: Railway + GitHub 연동으로 git push만 하면 자동 재배포
4. **테스트 필수**: 한글 인코딩, 네트워크 에러 등 실제 동작 검증 필수
5. **문서화**: README에 설치법, 사용법 명시 (다른 MCP 프로젝트 참조)

## Conclusion

- Key message: MCP 서버 개발은 생각보다 간단합니다. 기존 백엔드 개발 지식에 MCP 스펙만 추가하면 됩니다. AI 도구의 도움을 받으면 30분 만에도 충분히 가능합니다.
- Call to action:
  - 완성 코드 확인: https://github.com/greatSumini/naver-finance-crawl-mcp
  - 여러분만의 MCP 아이디어를 떠올려보세요 (날씨 API, 뉴스 크롤러, 업무 자동화 등)
  - npm에 퍼블리싱해서 커뮤니티와 공유하기
- Closing thought: "Claude에게 '카카오 주식 정보 가져와줘'라고 말했을 때 실시간 데이터가 나오는 순간의 짜릿함. 여러분도 직접 만든 MCP로 경험해보세요."

---

## Notes for Writing

### Quotes to include:
- "서버 사이드 렌더링된 HTML의 내용을 view-source: 프리픽스로 확인할 수 있어요"
- "레일웨이는 Vercel 같은 느낌이에요. 워낙 쉽습니다"
- "당신은 시니어 데이터 엔지니어이며 크롤링 전문가입니다" (페르소나 활용 예시)
- "깃이그노어는 버전 관리를 안 할 걸 빼는 용도"

### Statistics to feature:
- 개발 시간: 약 30분 (설계부터 배포까지)
- 구현 기능: 2개 (개별 종목 크롤링, 인기 종목 TOP 30)
- 배포 플랫폼: Railway (자동 배포), npm (패키지 공유)

### Code examples:
1. 프로젝트 셋업 프롬프트 (TypeScript + Axios + Cheerio)
2. HTML 구조 분석 프롬프트 (AI Studio)
3. 시니어 페르소나 코드 리뷰 프롬프트
4. MCP 변환 프롬프트 (server.ts 생성)
5. npm 퍼블리싱 프롬프트
6. Cursor 활용 예시 (실제 사용 명령)

### Internal links:
- 프롬프트 엔지니어링 관련 글 (AI 코딩 도구 활용법)
- Claude Code 튜토리얼 (에이전트 만들기)

### External links:
- GitHub 레포지토리: https://github.com/greatSumini/naver-finance-crawl-mcp
- Railway 공식 사이트: https://railway.app
- MCP 공식 문서: https://modelcontextprotocol.io
- Cheerio 문서: https://cheerio.js.org
- TypeScript 공식 문서: https://www.typescriptlang.org

### Visual elements to consider:
1. 프로젝트 전체 구조 다이어그램 (크롤러 → MCP → 배포)
2. Railway 배포 설정 스크린샷
3. Cursor에서 MCP 동작하는 화면
4. 네이버 증권 HTML 구조 예시
5. Before/After: HTTP 서버 vs MCP 서버 코드 비교

### Key technical terms to explain:
- MCP (Model Context Protocol): Claude와 외부 도구를 연결하는 프로토콜
- SSR (Server Side Rendering): 서버에서 HTML을 미리 렌더링하는 방식
- Cheerio: jQuery 스타일의 HTML 파싱 라이브러리
- .gitignore: Git 버전 관리 제외 목록
- Tool (MCP 용어): MCP에서 제공하는 기능 단위

### Tone adjustments:
- 기술적 깊이는 유지하되 초보자도 따라할 수 있도록 단계별 설명
- 실패 사례와 해결법도 포함하여 현실적인 튜토리얼 느낌
- "해보세요", "만들어봅시다" 등 참여형 어투 사용
- 프롬프트 예시는 그대로 복사해서 쓸 수 있도록 구체적으로 제시

### Common pitfalls to address:
1. .gitignore 미설정으로 node_modules 전체 커밋
2. 한글 인코딩 깨짐 문제
3. Railway 빌드 커맨드를 npm 대신 pnpm으로 설정 안 함
4. npm 패키지명 중복
5. MCP 테스트 없이 바로 배포하여 동작 안 함

### SEO keywords:
- MCP 서버 개발
- Claude MCP 만들기
- 네이버 증권 크롤링
- TypeScript 크롤러
- Railway 배포
- npm 퍼블리싱
- AI 에이전트 개발
- Claude Code 튜토리얼
