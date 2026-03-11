# Harness Engineering: OpenAI Codex 에이전트 기반 소프트웨어 개발

> **OpenAI의 5개월 실험: 사람이 코드를 전혀 작성하지 않고 AI 에이전트로만 제품 개발**

원문: [OpenAI - Harness Engineering](https://openai.com/ko-KR/index/harness-engineering/)

---

## 📚 목차

1. [개요](#개요)
2. [핵심 성과](#핵심-성과)
3. [Harness의 정의](#harness의-정의)
4. [사람 역할의 변화](#사람-역할의-변화)
5. [컨텍스트 관리](#컨텍스트-관리)
6. [에이전트 우선 아키텍처](#에이전트-우선-아키텍처)
7. [제약 조건 기반 설계](#제약-조건-기반-설계)
8. [고속 개발 워크플로우](#고속-개발-워크플로우)
9. [황금 원칙과 자동 정리](#황금-원칙과-자동-정리)
10. [교훈 및 인사이트](#교훈-및-인사이트)

---

## 개요

### 실험의 배경

OpenAI 팀은 **2025년 8월**부터 5개월간 혁신적인 실험을 진행했습니다:

> **"수동으로 코드 라인을 전혀 작성하지 않고 소프트웨어 제품의 내부 베타를 구축하고 출시"**

**제약 조건**:
- ❌ 사람이 직접 코드 작성 금지
- ✅ **Codex (AI 에이전트)**가 모든 코드 생성
- ✅ 사람은 **프롬프트, 환경 설계, 피드백**만 제공

**목적**:
- 엔지니어링 속도를 몇 배로 높이는 방법 탐구
- 에이전트 중심 개발 환경의 최적화 패턴 발견
- 사람의 역할이 "코딩"에서 "조율"로 전환될 때의 변화 이해

---

## 핵심 성과

### 📊 정량적 성과

| 지표 | 결과 |
|------|------|
| **개발 기간** | 5개월 (2025년 8월 ~ 2026년 1월) |
| **코드 라인** | **약 100만 라인** |
| **팀 규모** | 3명 → 7명 (증가) |
| **Pull Requests** | **1,500개** |
| **평균 처리량** | **3.5 PR/일/인** |
| **코드 작성 시간** | 수작업 대비 **1/10** |
| **사용자** | 수백 명 (내부 + 알파 테스터) |

### ✨ 정성적 성과

- ✅ 실제 제품 출시 및 일일 사용자 확보
- ✅ 프로덕션 환경 배포, 장애 대응, 수리 작업 완료
- ✅ 코드베이스 전체가 에이전트에 의해 유지관리됨
- ✅ 엔지니어링 속도 **10배** 향상

**포함 범위**:
- 애플리케이션 로직
- 테스트 (100% 커버리지 목표)
- CI/CD 구성
- 문서화
- 관측 가능성 (Observability)
- 내부 툴링
- PR 리뷰 및 피드백

---

## Harness의 정의

### "Harness"란 무엇인가?

**Harness Engineering**은 AI 에이전트가 효율적으로 작업할 수 있도록 설계한 **환경, 인프라, 프레임워크**를 의미합니다.

**전통적 의미**:
- 말에게 씌우는 마구 (Harness) → 힘을 전달하는 장치
- 테스트 하네스 (Test Harness) → 소프트웨어 테스트 프레임워크

**OpenAI의 정의**:
> "에이전트가 안정적인 작업을 수행할 수 있도록 **환경을 설계하고**, **의도를 명시하며**, **피드백 루프를 구축**하는 것"

**구성 요소**:
1. **도구 (Tools)**: 에이전트가 사용할 CLI, SDK, 스크립트
2. **추상화 (Abstractions)**: 아키텍처 레이어, 모듈 경계
3. **문서화 (Documentation)**: AGENTS.md, 설계 문서, 실행 계획
4. **제약 조건 (Constraints)**: 린터, 테스트, 아키텍처 규칙
5. **피드백 루프 (Feedback Loops)**: 리뷰, 검증, 자동 수정

---

## 사람 역할의 변화

### Before: 전통적 개발

```
사람의 업무:
  1. 요구사항 분석
  2. 설계
  3. ✍️ 코드 작성 (핵심)
  4. 테스트
  5. 리뷰
  6. 배포
```

**시간 분배**: 코딩 60% + 기타 40%

---

### After: 에이전트 중심 개발

```
사람의 업무:
  1. 🏗️ 환경 설계 (핵심)
  2. 📝 의도 명시 (프롬프트)
  3. 🔄 피드백 루프 구축
  4. 🎯 목표 설정 및 우선순위
  5. ✅ 결과 검증
  6. 🔧 도구 및 추상화 개선
```

**시간 분배**: 환경 설계 60% + 검증 40%

**핵심 변화**:
- 코드 작성 → **시스템 설계**
- 개인 생산성 → **레버리지 극대화**
- 단기 작업 → **장기 인프라 투자**

---

### 사람의 새로운 책임

#### 1. 환경 설계

**질문**:
- 에이전트가 성공하려면 어떤 도구가 필요한가?
- 어떤 추상화가 복잡성을 줄여주는가?
- 제약 조건을 어떻게 강제할 것인가?

**예시**:
- Git worktree별로 앱 부팅 → 에이전트가 변경사항마다 독립 인스턴스 실행
- Chrome DevTools Protocol 연결 → DOM 스냅샷, 스크린샷, UI 검증
- 로컬 관측 가능성 스택 → LogQL/PromQL로 로그/메트릭 쿼리

#### 2. 의도 명시

**프롬프트 예시**:
```
"서비스 시작이 800ms 이내에 완료되도록 최적화하세요."
"이 네 가지 핵심 사용자 여정에서 어떤 스팬도 2초를 초과하지 않도록 하세요."
"경계에서 데이터 형태를 파싱하세요 (Parse, don't validate)."
```

**효과적인 프롬프트 특징**:
- 명확한 성공 기준
- 측정 가능한 목표
- 제약 조건 명시
- 컨텍스트 제공

#### 3. 피드백 루프

**에이전트가 어려움을 겪으면**:
- ❌ "더 노력해" (X)
- ✅ **무엇이 누락되었는지 파악** (O)
  - 도구?
  - 문서?
  - 제약 조건?
  - 예제?

**개선 프로세스**:
```
실패 감지
  ↓
근본 원인 분석
  ↓
환경 개선 (도구/문서 추가)
  ↓
Codex가 수정사항 작성
  ↓
리포지토리에 반영
```

---

## 컨텍스트 관리

### 문제: 컨텍스트 과부하

**초기 실수**:
```
❌ 1,000페이지 거대 매뉴얼 작성
   → 에이전트가 중요한 정보를 놓침
   → 잘못된 제약 조건에 최적화
   → 모든 것이 "중요"하면 중요한 것은 없음
```

**결과**:
- 컨텍스트 희소 리소스 낭비
- 지침이 너무 많으면 지침이 안 됨
- 낡은 규칙의 무덤으로 변함
- 확인 및 유지관리 불가능

---

### 해결: AGENTS.md를 "목차"로

**새로운 접근**:
```
AGENTS.md (약 100줄)
  ↓ "맵" 역할
  ↓
docs/ 디렉터리 (구조화된 지식 베이스)
  ├── design/       # 설계 문서
  ├── architecture/ # 아키텍처
  ├── plans/        # 실행 계획
  ├── quality/      # 품질 기준
  └── debt/         # 기술 부채
```

**AGENTS.md 내용**:
```markdown
# AGENTS.md

이 리포지터리는 에이전트 우선으로 설계되었습니다.

## 아키텍처
→ docs/architecture/ARCHITECTURE.md 참조

## 설계 원칙
→ docs/design/PRINCIPLES.md 참조

## 실행 계획
→ docs/plans/ 디렉터리

## 품질 기준
→ docs/quality/QUALITY.md

...
```

**장점**:
- ✅ 점진적 공개 (Progressive Disclosure)
- ✅ 작고 안정적인 진입점
- ✅ 필요할 때만 상세 정보 탐색
- ✅ 기계적 검증 가능 (린터, CI)

---

### 지식 베이스 구조

```
repo/
├── AGENTS.md                # 100줄 목차
├── docs/
│   ├── design/
│   │   ├── PRINCIPLES.md    # 핵심 원칙
│   │   ├── decisions/       # 설계 결정 (ADR)
│   │   └── validation/      # 검증 상태
│   ├── architecture/
│   │   ├── ARCHITECTURE.md  # 최상위 맵
│   │   ├── domains/         # 비즈니스 도메인
│   │   └── layers/          # 레이어 구조
│   ├── plans/
│   │   ├── active/          # 진행 중인 계획
│   │   ├── completed/       # 완료된 계획
│   │   └── backlog/         # 백로그
│   ├── quality/
│   │   ├── QUALITY.md       # 품질 등급
│   │   └── coverage/        # 커버리지
│   └── debt/
│       └── DEBT.md          # 알려진 기술 부채
```

---

### 실행 계획 (Execution Plans)

**작은 변경**:
- 일시적이고 간단한 계획
- 프롬프트에 직접 명시

**복잡한 작업**:
- [실행 계획 문서](https://cookbook.openai.com/articles/codex_exec_plans)로 작성
- 리포지토리에 버전 관리
- 진행 상황 및 의사결정 로그 포함

**예시**:
```markdown
# plans/active/user-auth-migration.md

## 목표
사용자 인증을 OAuth 2.0으로 마이그레이션

## 단계
- [x] 1. OAuth 라이브러리 선택
- [x] 2. 프로토타입 구현
- [ ] 3. 기존 세션 마이그레이션 (진행 중)
- [ ] 4. 레거시 코드 제거

## 의사결정
- 2025-08-15: passport.js 대신 @auth/core 선택 (이유: TS 지원)
- 2025-08-20: 점진적 마이그레이션 (Big Bang 회피)

## 블로커
- 없음
```

---

### 기계적 검증

**린터 예시**:
```typescript
// lint-docs-structure.ts
// docs/ 디렉터리 구조 검증

function validateDocsStructure() {
  const requiredFiles = [
    'docs/architecture/ARCHITECTURE.md',
    'docs/design/PRINCIPLES.md',
    'docs/quality/QUALITY.md',
  ];
  
  for (const file of requiredFiles) {
    if (!fs.existsSync(file)) {
      throw new Error(`Missing required doc: ${file}`);
    }
  }
  
  // 교차 링크 검증
  const brokenLinks = findBrokenLinks('docs/');
  if (brokenLinks.length > 0) {
    throw new Error(`Broken links: ${brokenLinks.join(', ')}`);
  }
}
```

**CI 작업**:
```yaml
# .github/workflows/docs-check.yml
name: Docs Validation

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm run lint:docs
```

---

### Doc Gardening Agent

**정기적 문서 정리**:
```
Cron (매일)
  ↓
Doc Gardening Agent 실행
  ↓
실제 코드와 문서 불일치 탐지
  ↓
수정 PR 자동 생성
  ↓
리뷰 → 병합
```

**예시**:
```
PR #1234: Update stale API documentation

Detected:
- `getUserProfile()` signature changed
- Return type now includes `avatarUrl`

Fixed:
- Updated docs/api/user.md
- Added migration note
```

---

## 에이전트 우선 아키텍처

### 핵심 원칙

> "코드베이스가 전적으로 에이전트에 의해 생성되었기 때문에,  
> 우선적으로 **Codex의 가독성**에 최적화되어 있습니다."

**설계 철학**:
- 사람 중심 (Human-First) ❌
- **에이전트 중심 (Agent-First)** ✅

---

### 리포지터리 = 단일 진실 공급원

**접근 가능한 것만 존재**:
```
✅ 리포지토리 내 버전 관리된 아티팩트
   - 코드
   - 마크다운 문서
   - 스키마
   - 실행 계획

❌ 에이전트가 접근 불가
   - Google Docs
   - Slack 대화
   - 사람들의 머릿속 지식
```

**결과**:
- 중요한 결정은 **모두 문서화**
- Slack 토론 → ADR (Architecture Decision Record)로 승격
- 암묵지 (Tacit Knowledge) → 명시지 (Explicit Knowledge)

---

### 에이전트 온보딩

**신입 사원 온보딩처럼**:
```
사람 신입:
  - 제품 원칙
  - 엔지니어링 규범
  - 팀 문화
  - 이모지 선호도 (!)

에이전트 온보딩:
  - 동일한 정보를 docs/에 문서화
  - AGENTS.md에서 맵 제공
  - 점진적으로 학습
```

**효과**:
- 더 나은 결과물
- 일관된 스타일
- 컨텍스트 인식 증가

---

### 기술 선택: "지루한" 기술 선호

**에이전트가 선호하는 기술 특성**:
1. **결합성 (Coupling)**: 명확한 의존성
2. **API 안정성**: 예측 가능한 동작
3. **학습 데이터 내 표현**: 모델이 이미 학습한 패턴

**예시**:
```
공개 라이브러리 (p-limit) vs 자체 구현
  ↓
판단: 자체 구현 선택

이유:
  - OpenTelemetry 계측과 긴밀 통합
  - 100% 테스트 커버리지
  - 런타임 동작을 정확히 제어
  - 에이전트가 내부 코드를 직접 읽고 수정 가능
```

**트레이드오프**:
```
"지루한" 기술:
  ✅ 에이전트가 모델링하기 쉬움
  ✅ 문서화 잘 되어 있음
  ✅ 예측 가능
  ❌ 최신 기능 부족

"최첨단" 기술:
  ✅ 최신 기능
  ✅ 성능 좋음
  ❌ 문서 부족
  ❌ API 변경 잦음
  ❌ 에이전트가 학습 안 됨
```

---

## 제약 조건 기반 설계

### 엄격한 아키텍처 레이어링

**문제**:
- 에이전트는 기존 패턴을 복제함
- 나쁜 패턴도 퍼져나감
- 시간이 지나면 드리프트 발생

**해결**:
- 엄격한 경계 설정
- 기계적 강제

---

### 도메인 레이어 구조

```
각 비즈니스 도메인 (예: 앱 설정):

  UI Layer
    ↑ (단방향)
  Runtime Layer
    ↑
  Service Layer
    ↑
  Repository Layer
    ↑
  Config Layer
    ↑
  Types Layer

교차 관심사 (Cross-cutting):
  - Providers (인증, 커넥터, 텔레메트리, 기능 플래그)
```

**규칙**:
1. 코드는 위로만 흐름 (하위 레이어는 상위 레이어를 모름)
2. 교차 관심사는 Providers를 통해서만 접근
3. 그 외 모든 의존성은 **금지**

---

### 맞춤 린터로 강제

**예시 1: 레이어 의존성 검증**
```typescript
// lint-layer-dependencies.ts

function validateLayerDependencies() {
  const graph = buildDependencyGraph();
  
  for (const [source, targets] of graph.entries()) {
    const sourceLayer = getLayer(source);
    
    for (const target of targets) {
      const targetLayer = getLayer(target);
      
      if (!isAllowedDependency(sourceLayer, targetLayer)) {
        throw new Error(
          `Illegal dependency: ${source} (${sourceLayer}) → ${target} (${targetLayer})\n` +
          `Hint: ${sourceLayer} can only depend on ${getAllowedLayers(sourceLayer).join(', ')}`
        );
      }
    }
  }
}
```

**예시 2: 파일 크기 제한**
```typescript
// lint-file-size.ts

const MAX_FILE_SIZE = 500; // lines

function validateFileSize(filePath: string) {
  const lines = fs.readFileSync(filePath, 'utf-8').split('\n');
  
  if (lines.length > MAX_FILE_SIZE) {
    throw new Error(
      `File too large: ${filePath} (${lines.length} lines)\n` +
      `Max: ${MAX_FILE_SIZE} lines\n` +
      `Hint: Split into smaller modules with clear responsibilities`
    );
  }
}
```

---

### 구조적 테스트

**예시: 명명 규칙**
```typescript
// test/structure/naming.test.ts

describe('Naming conventions', () => {
  it('Schema files must end with .schema.ts', () => {
    const schemaFiles = glob.sync('src/**/*schema*');
    
    for (const file of schemaFiles) {
      expect(file).toMatch(/\.schema\.ts$/);
    }
  });
  
  it('Type definitions must be in types/', () => {
    const typeFiles = glob.sync('src/**/types/**/*.ts');
    
    for (const file of typeFiles) {
      const content = fs.readFileSync(file, 'utf-8');
      expect(content).not.toMatch(/export\s+function/); // No functions in type files
    }
  });
});
```

---

### 취향 불변성 (Taste Invariants)

**예시**:
1. **구조화된 로깅**
   ```typescript
   // ❌ 금지
   console.log('User logged in');
   
   // ✅ 허용
   logger.info('user.login', { userId: '123', timestamp: Date.now() });
   ```

2. **경계에서 파싱**
   ```typescript
   // ❌ 금지
   function processUser(data: any) {
     const name = data.name; // 검증 없음
   }
   
   // ✅ 허용
   function processUser(data: unknown) {
     const user = UserSchema.parse(data); // Zod로 검증
     const name = user.name;
   }
   ```

3. **플랫폼별 안정성**
   ```typescript
   // 모든 async 함수는 에러 핸들링 필수
   async function fetchUser(id: string): Promise<User> {
     try {
       const response = await api.get(`/users/${id}`);
       return UserSchema.parse(response.data);
     } catch (error) {
       logger.error('user.fetch.failed', { id, error });
       throw new UserFetchError(id, error);
     }
   }
   ```

---

## 고속 개발 워크플로우

### 최소한의 차단 게이트

**전통적 워크플로우**:
```
PR 생성
  ↓
모든 테스트 통과 대기 (필수)
  ↓ (테스트 불안정 시 재실행 반복)
  ↓
코드 리뷰 대기
  ↓
승인 후 병합
```

**처리량**: 하루 1-2 PR

---

**에이전트 중심 워크플로우**:
```
PR 생성
  ↓
핵심 테스트만 차단 (나머지는 비차단)
  ↓ (불안정한 테스트는 후속 PR로 수정)
  ↓
에이전트 자동 리뷰
  ↓
사람 리뷰 (선택)
  ↓
빠른 병합
```

**처리량**: 하루 3.5 PR/인

**근거**:
> "수정 비용이 저렴하고 대기 시간은 오래 걸립니다."

- 에이전트는 빠르게 수정 가능
- 사람의 대기 시간이 병목
- 완벽함보다 속도 우선

---

### 에이전트 자동 리뷰

**Ralph Wiggum Loop**:
```
Codex가 PR 생성
  ↓
Codex가 자체 변경사항 로컬 리뷰
  ↓
추가 에이전트 리뷰어 요청
  ↓
피드백에 응답 및 수정
  ↓
모든 에이전트 리뷰어 만족까지 반복
  ↓
(사람 리뷰는 선택)
  ↓
자동 병합
```

**효과**:
- 사람의 QA 병목 해소
- 24/7 리뷰 가능
- 일관된 리뷰 품질

---

### 에이전트가 읽는 컨텍스트

**도구 직접 사용**:
- `gh` (GitHub CLI)
- 로컬 스크립트
- 리포지터리 내장 스킬

**UI 직접 검증**:
- Chrome DevTools Protocol
- DOM 스냅샷
- 스크린샷
- 탐색 작업

**로그/메트릭 쿼리**:
- LogQL로 로그 쿼리
- PromQL로 메트릭 쿼리
- 워크트리별 격리된 관측 가능성 스택

**결과**:
- 사람이 복사/붙여넣기 불필요
- 에이전트가 직접 컨텍스트 수집
- 버그 재현 및 수정 검증 자동화

---

### 한 번의 실행 = 6시간

**장시간 자율 작업**:
```
프롬프트: "이 버그를 수정하세요"
  ↓
Codex 실행 (6시간+)
  ↓
- 버그 재현
- 동영상 녹화 (재현)
- 수정사항 구현
- 로컬 검증
- 동영상 녹화 (수정 확인)
- PR 열기
- 에이전트 리뷰 응답
- 빌드 실패 감지 및 수정
- 판단 필요 시에만 사람 에스컬레이션
- 변경사항 병합
  ↓
완료 (사람은 잠자는 동안)
```

**가능 조건**:
- 리포지터리 특정 구조/툴링
- 아직 일반화 불가
- 상당한 투자 필요

---

## 황금 원칙과 자동 정리

### 문제: AI 슬로프 (AI Slop)

**초기 경험**:
```
에이전트가 생성한 코드
  ↓
불균일하거나 최적 상태 아닌 패턴 복제
  ↓
시간이 지나면 드리프트 발생
  ↓
팀이 매주 금요일 (20% 시간) 수동 정리
  ↓
확장 안 됨 ❌
```

---

### 해결: 황금 원칙 + 자동 가비지 컬렉션

**황금 원칙 (Golden Rules)**:
- 리포지터리에 직접 인코딩
- 가독성과 일관성 유지
- 기계적으로 강제 가능

**예시**:
1. **공유 유틸리티 선호**
   ```typescript
   // ❌ 금지: 직접 만든 헬퍼
   function myMapWithConcurrency(items, fn, concurrency) { ... }
   
   // ✅ 허용: 공유 패키지
   import { mapWithConcurrency } from '@repo/utils';
   ```

2. **경계에서 검증**
   ```typescript
   // ❌ 금지: YOLO 스타일
   const data = await fetch(url).then(r => r.json());
   const name = data.name; // 형태를 추측
   
   // ✅ 허용: 파싱 및 검증
   const data = await fetch(url).then(r => r.json());
   const validated = UserSchema.parse(data);
   const name = validated.name;
   ```

3. **타입 지정된 SDK 의존**
   ```typescript
   // ❌ 금지: 수동 HTTP 호출
   const response = await fetch('/api/users');
   const users = await response.json(); // 타입 없음
   
   // ✅ 허용: 타입 지정된 클라이언트
   const users = await apiClient.users.list(); // User[] 타입
   ```

---

### 자동 정리 에이전트

**정기 실행 (Cron)**:
```
매일 실행
  ↓
편차 검사 (Drift Detection)
  ↓
- 황금 원칙 위반?
- 낡은 패턴 사용?
- 중복 코드 존재?
  ↓
품질 등급 업데이트
  ↓
대상 리팩터링 PR 생성
  ↓
1분 이내 리뷰 가능
  ↓
자동 병합
```

**효과**:
> "기술 부채를 고금리 대출처럼 다룹니다.  
> 한꺼번에 갚기보다 조금씩 꾸준히 갚습니다."

- 나쁜 패턴이 퍼지기 전에 포착
- 매일 해결 (며칠/몇 주 방치 안 함)
- 사람의 취향이 코드 전체에 지속 반영

---

## 교훈 및 인사이트

### 1. 초기 진행이 느림

**예상**:
- Codex는 강력함 → 빠른 개발

**실제**:
- 초기에 매우 더딤
- 이유: **환경이 갖춰지지 않음**

**교훈**:
> "에이전트의 역량이 부족해서가 아니라  
> 도구, 추상화, 내부 구조가 부족했기 때문"

**대응**:
- 큰 목표를 작은 빌딩 블록으로 세분화
- 에이전트가 블록을 구성하도록 유도
- 실패 시 "더 열심히"가 아닌 "환경 개선"

---

### 2. 컨텍스트가 왕

**교훈**:
> "Codex에 1,000페이지 설명서가 아닌 **맵**을 제공하세요."

**효과적인 컨텍스트**:
- 짧은 진입점 (AGENTS.md)
- 구조화된 지식 베이스 (docs/)
- 점진적 공개
- 기계적 검증

**비효과적인 컨텍스트**:
- 거대한 단일 파일
- 모든 것이 "중요"
- 낡은 정보
- 검증 불가능

---

### 3. 제약이 자유를 준다

**역설**:
- 사람: 제약 = 창의성 제한
- 에이전트: 제약 = 명확한 경계 = 효과적 작업

**예시**:
```
엄격한 레이어링 규칙:
  사람: "너무 제한적이야"
  에이전트: "어디에 코드를 둘지 명확해!"

맞춤 린터 오류 메시지:
  사람: "귀찮아"
  에이전트: "수정 방법을 바로 알았어!"
```

**원칙**:
> "중앙에서 경계를 설정하고,  
> 로컬에서는 자율성을 허용"

---

### 4. 규율은 코드가 아닌 스캐폴딩에

**전통적 관점**:
- 규율 = 깨끗한 코드 작성

**에이전트 중심 관점**:
- 규율 = 환경, 도구, 피드백 루프 설계

**변화**:
```
코드 품질:
  Before: 사람이 직접 작성하며 품질 유지
  After: 환경이 품질을 강제 (린터, 테스트, 자동 정리)

일관성:
  Before: 코드 리뷰로 일관성 유지
  After: 구조적 제약으로 일관성 보장

지식:
  Before: 사람의 머릿속
  After: 리포지터리에 명시화
```

---

### 5. 수정 비용 vs 대기 시간

**트레이드오프**:
```
처리량 낮은 환경 (전통적):
  - 수정 비용 높음 (사람이 직접)
  - 대기 시간 저렴 (여유 있음)
  → 완벽함 우선

처리량 높은 환경 (에이전트):
  - 수정 비용 낮음 (에이전트가 빠르게)
  - 대기 시간 비쌈 (병목)
  → 속도 우선
```

**결정**:
- 차단 게이트 최소화
- PR 수명 짧게
- 불안정한 테스트는 후속 수정
- 빠른 병합 → 빠른 수정

---

### 6. 사람의 취향을 시스템에 인코딩

**프로세스**:
```
사람 리뷰 코멘트
  ↓
패턴 파악
  ↓
문서화 or 린터로 승격
  ↓
모든 코드에 자동 적용
  ↓
에이전트가 학습
```

**예시**:
```
리뷰 코멘트: "이 함수가 너무 길어요"
  ↓
린터 규칙: 함수 최대 50줄
  ↓
오류 메시지: "함수가 너무 깁니다 (75줄). 더 작은 함수로 분리하세요."
  ↓
에이전트: 자동으로 50줄 이하로 작성
```

**효과**:
- 한 번 인코딩하면 모든 곳에 적용
- 사람의 시간 레버리지 극대화
- 일관성 자동 유지

---

### 7. 아직 모르는 것들

**미해결 질문**:
1. **장기 일관성**
   - 수년에 걸쳐 아키텍처가 어떻게 진화하는가?
   - 드리프트를 완전히 방지할 수 있는가?

2. **사람의 판단**
   - 어떤 결정에 사람이 가장 중요한가?
   - 판단을 어떻게 인코딩하여 복합 활용하는가?

3. **모델 진화**
   - 더 강력한 모델이 나오면 어떻게 변하는가?
   - 현재 제약 조건이 불필요해지는가?

**현재 확실한 것**:
> "소프트웨어를 구축하는 데는 여전히 규율이 필요하지만,  
> 규율은 **코드보다는 스캐폴딩**에서 더 많이 드러납니다."

---

## 요약

### 핵심 메시지

1. **사람의 역할 변화**
   - 코딩 → 환경 설계, 프롬프트, 피드백

2. **Harness = 에이전트 성공을 위한 환경**
   - 도구, 추상화, 문서, 제약, 피드백 루프

3. **컨텍스트 관리가 핵심**
   - 맵 제공 (AGENTS.md)
   - 구조화된 지식 베이스 (docs/)
   - 점진적 공개

4. **에이전트 우선 아키텍처**
   - 리포지터리 = 단일 진실 공급원
   - 에이전트가 읽기 쉬운 코드
   - "지루한" 기술 선호

5. **제약 조건 기반 설계**
   - 엄격한 레이어링
   - 맞춤 린터로 강제
   - 취향 불변성 인코딩

6. **고속 개발 워크플로우**
   - 최소한의 차단 게이트
   - 에이전트 자동 리뷰
   - 수정 비용 < 대기 시간

7. **황금 원칙 + 자동 정리**
   - 기술 부채를 조금씩 꾸준히
   - 정기적 자동 리팩터링
   - 사람의 취향을 시스템에 인코딩

---

## 참고 자료

### 공식 문서

1. **OpenAI - Harness Engineering**
   - https://openai.com/ko-KR/index/harness-engineering/
   - 원문 (한국어)

2. **OpenAI Cookbook - Execution Plans**
   - https://cookbook.openai.com/articles/codex_exec_plans
   - 실행 계획 작성 가이드

3. **OpenAI Codex**
   - https://openai.com/codex/
   - Codex 에이전트 소개

### 관련 개념

4. **Architecture Decision Records (ADR)**
   - https://adr.github.io/
   - 설계 결정 문서화

5. **ARCHITECTURE.md**
   - https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html
   - 아키텍처 문서 작성법

6. **Parse, Don't Validate**
   - https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
   - 경계에서 파싱하기

7. **AI is Forcing Us to Write Good Code**
   - https://bits.logic.inc/p/ai-is-forcing-us-to-write-good-code
   - 에이전트가 선호하는 코드 구조

---

## 부록

### A. 용어집

| 용어 | 정의 |
|------|------|
| **Harness** | 에이전트가 효율적으로 작업할 수 있도록 설계한 환경/인프라 |
| **Codex** | OpenAI의 코드 생성 AI 에이전트 |
| **Agent-First** | 에이전트 가독성에 최적화된 설계 철학 |
| **AGENTS.md** | 에이전트를 위한 진입점/목차 문서 |
| **황금 원칙** | 코드베이스 일관성을 위한 인코딩된 규칙 |
| **AI Slop** | 에이전트가 생성한 불균일한 코드 |
| **Doc Gardening** | 문서 자동 정리 에이전트 |
| **Drift** | 시간에 따른 아키텍처 일관성 저하 |

---

### B. 프로젝트 타임라인

```
2025년 8월 말
  ↓
첫 커밋 (빈 리포지터리)
  ↓
GPT-5로 초기 스캐폴드 생성
  ↓
5개월 개발
  ↓
2026년 1월
  ↓
100만 라인, 1,500 PR
내부 베타 출시
수백 명 사용자
```

---

### C. 팀 성장

```
초기: 3명 엔지니어
  → 3.5 PR/일/인

현재: 7명 엔지니어
  → 처리량 증가 (정확한 수치 미공개)
```

---

## 결론

OpenAI의 Harness Engineering 실험은 **소프트웨어 개발의 미래**를 보여줍니다:

1. **사람의 역할**: 코더 → 환경 설계자
2. **속도**: 10배 향상 가능
3. **품질**: 제약 조건과 자동화로 유지
4. **규율**: 코드가 아닌 스캐폴딩에서

**가장 어려운 과제**:
> "에이전트가 복잡하고 안정적인 소프트웨어를  
> 대규모로 구축하고 유지관리하는 데 도움이 되는  
> **환경, 피드백 루프, 제어 시스템을 설계**하는 것"

**미래**:
- 에이전트가 소프트웨어 라이프사이클에서 더 많은 부분 차지
- 환경 설계 능력이 핵심 경쟁력
- "AI와 함께 일하기"가 표준이 됨

---

**⭐ 핵심 메시지**

> "코드를 작성하지 마세요.  
> 에이전트가 코드를 잘 작성할 수 있는 **환경**을 만드세요."

---

**문의 및 논의**
- OpenAI 공식 사이트: https://openai.com/
- Codex: https://openai.com/codex/
