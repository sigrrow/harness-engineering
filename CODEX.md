# Codex - AI 코딩 파트너

> **OpenAI의 에이전트 기반 코딩 플랫폼**

---

## 📖 개요

**Codex**는 OpenAI의 최첨단 코딩 모델로 구동되는 AI 코딩 에이전트입니다. 단순한 코드 완성을 넘어, 기능 구현, 복잡한 리팩터링, 마이그레이션 등 **종단간(end-to-end) 작업을 자율적으로 완료**합니다.

---

## 🎯 핵심 특징

### 1. 실제 엔지니어링 작업 수행

**기능**:
- 일상적인 Pull Request부터 가장 어려운 문제까지
- 기능 구축, 복잡한 리팩터링, 마이그레이션
- GPT-5 기반 frontier 코딩 모델

**예시**:
```
사용자: "사용자 인증 시스템을 OAuth 2.0으로 마이그레이션"
Codex: 
  → 현재 코드 분석
  → 마이그레이션 계획 수립
  → 단계별 구현
  → 테스트 작성 및 검증
  → PR 생성 및 리뷰 요청
```

---

### 2. 멀티 에이전트 워크플로우

**Codex 앱 = 에이전트 코딩의 커맨드 센터**

**기능**:
- **Worktrees**: 병렬 작업 환경
- **Cloud Environments**: 격리된 실행 환경
- **병렬 처리**: 여러 에이전트가 동시에 프로젝트 전반에서 작업

**결과**:
```
전통적: 몇 주 소요
Codex: 며칠 완료
```

---

### 3. Skills - 팀 방식에 적응

**정의**: Codex가 코드 작성을 넘어 제품 개발에 기여하는 방식

**기능**:
- 코드 이해
- 프로토타이핑
- 문서화
- **팀 표준에 맞춤**

**예시**:
```yaml
# .codex/skills/review.yaml
review_checklist:
  - "테스트 커버리지 80% 이상"
  - "TypeScript strict 모드 통과"
  - "문서화 업데이트"
  - "성능 영향 분석"
```

---

### 4. Automations - 백그라운드 작업

**정의**: Codex가 프롬프트 없이 자동으로 수행하는 작업

**자동화 가능한 작업**:
- Issue 트리아지
- Alert 모니터링
- CI/CD 유지관리
- 의존성 업데이트

**결과**: 개발자는 제품 구축에 집중

---

### 5. 품질 향상

**Codex가 제공하는 품질**:
- 더 철저한 설계
- 포괄적 테스트
- 고신호 코드 리뷰
- 조기 이슈 발견

**효과**: 팀 전체의 기준선 품질 향상

---

## 💻 플랫폼

### Codex 어디서나

모든 Codex 인스턴스는 **ChatGPT 계정**으로 연결됩니다.

```
1. Codex App (웹/데스크톱)
   ↓ 작업 시작
   
2. Editor (VS Code, etc.)
   ↓ 코드 편집
   
3. Terminal (CLI)
   ↓ 명령 실행
```

---

### Codex App

**기능**:
- 멀티 에이전트 조율
- Worktrees 관리
- Cloud 환경
- 진행 상황 시각화

---

### Codex Editor Extension

**기능**:
- 인라인 코드 제안
- 컨텍스트 인식 완성
- 리팩터링 제안
- 실시간 협업

---

### Codex CLI

**기능**:
- 터미널에서 Codex 제어
- 스크립트 통합
- CI/CD 파이프라인 연동

**예시**:
```bash
# 기능 구현
codex "Add JWT authentication to the API"

# 테스트 생성
codex "Write tests for user service"

# 리뷰
codex review
```

---

## 🏆 실제 사용 사례

### Wonderful (Daniel Sikorskiy, Chief Architect)

> "Wonderful에서 Codex CLI는 깊은 추론과 이해가 필요한 핵심 기술 및 아키텍처 작업을 위한 다른 모든 에이전트 하네스를 완전히 대체했습니다."

---

### Harvey (Joey Wang, Mobile Lead)

> "Harvey에서 Codex는 초기 반복 시간을 30-50% 단축하여 엔지니어가 시스템 설계와 고레버리지 의사결정에 집중할 수 있게 했습니다."

---

### Sierra (Tess Rosania, Software Engineer)

> "Codex를 사용하면 이전에 분기(quarter)가 걸렸던 작업을 주말에 배송합니다. 그렇지 않았다면 할 수 없었던 프로젝트를 위한 필수 도구가 되었습니다."

---

### Ramp (Austin Ray, AI Dev X Team Lead)

> "최근 Codex 릴리스는 단계적 변화였습니다. Codex PR 리뷰는 우리 팀이 놓쳤을 버그를 잡아내고, 덕분에 더 자신 있게 배송합니다."

---

### Duolingo (Aaron Wang, Senior Software Engineer)

> "Codex는 백엔드 Python 코드 리뷰 벤치마크에서 최고 성능을 보였습니다. 까다로운 하위 호환성 문제를 잡아내고 다른 봇이 놓친 어려운 버그를 일관되게 발견한 유일한 도구였습니다."

---

### Cisco Meraki (Tres Wong-Godfrey, Tech Lead)

> "다른 팀의 코드베이스를 릴리스를 위해 업데이트해야 했습니다. Codex가 리팩터링과 테스트 생성을 처리하여 완전히 테스트된 코드를 빠르게 전달했고, 추가 위험 없이 일정대로 기능을 유지했습니다."

---

## 🛠️ 주요 기능

### 1. 종단간 작업 완료

**워크플로우**:
```
사용자 프롬프트
  ↓
코드베이스 분석
  ↓
설계 계획 수립
  ↓
코드 구현
  ↓
테스트 작성
  ↓
자체 리뷰
  ↓
PR 생성
  ↓
에이전트 간 리뷰
  ↓
수정 및 개선
  ↓
병합
```

---

### 2. 컨텍스트 인식

**Codex가 이해하는 것**:
- 전체 리포지토리 구조
- 아키텍처 패턴
- 코딩 스타일
- 팀 관습
- 도메인 지식

---

### 3. 다중 언어 지원

**지원 언어**:
- Python, JavaScript/TypeScript
- Go, Rust, Java, C++
- Ruby, PHP, Swift, Kotlin
- 그 외 다수

---

### 4. 통합

**연동 가능**:
- GitHub, GitLab, Bitbucket
- VS Code, JetBrains IDEs
- CI/CD (GitHub Actions, CircleCI, etc.)
- Slack, Discord

---

## 📊 성과 지표

### 속도 향상

**Harvey 사례**:
```
초기 반복 시간: 30-50% 단축
```

**Sierra 사례**:
```
분기 작업 → 주말 완료
약 12배 빠름
```

---

### 품질 개선

**Ramp 사례**:
- 팀이 놓칠 버그 발견
- 높은 신뢰도로 배송

**Duolingo 사례**:
- 까다로운 하위 호환성 문제 감지
- 다른 도구가 놓친 버그 발견

---

## 🔗 Harness Engineering과의 관계

### Codex = 도구 (Tool)

**역할**: AI 코딩 에이전트

### Harness = 환경 (Environment)

**역할**: Codex가 효과적으로 작동하도록 설계된 인프라

**관계**:
```
Harness Engineering:
  환경 설계 + 문서화 + 제약 + 피드백 루프

Codex:
  환경 내에서 코드 생성 + 테스트 + 리뷰 + 병합
```

**비유**:
```
Harness = 경기장 (규칙, 인프라)
Codex = 선수 (실행자)
```

---

## 💡 베스트 프랙티스

### 1. 명확한 프롬프트

**나쁜 예**:
```
"로그인 기능 만들어"
```

**좋은 예**:
```
"JWT 기반 로그인 구현:
- Email/Password 인증
- Access token (15분) + Refresh token (7일)
- /api/auth/login, /api/auth/refresh 엔드포인트
- Express + TypeScript
- 기존 User 모델 활용
- 단위 테스트 포함"
```

---

### 2. AGENTS.md 활용

**예시**:
```markdown
# AGENTS.md

## Project Structure
- src/api/ - REST API endpoints
- src/services/ - Business logic
- src/models/ - Database models

## Coding Standards
- TypeScript strict mode
- ESLint + Prettier
- Test coverage > 80%

## Testing
- Unit: Vitest
- E2E: Playwright
- Run: `pnpm test`
```

---

### 3. Execution Plans 사용

복잡한 작업에는 PLANS.md 활용 (자세한 내용은 EXECUTION-PLANS.md 참조)

---

### 4. Skills 정의

팀 고유의 워크플로우 문서화

---

### 5. 점진적 검증

각 단계마다 검증:
```
구현 → 테스트 → 리뷰 → 수정 (반복)
```

---

## 🚀 시작하기

### 1. Codex 접근

**옵션**:
- ChatGPT Enterprise/Business/Edu
- Codex App (웹/데스크톱)
- VS Code Extension
- CLI

---

### 2. 프로젝트 설정

```bash
# 1. AGENTS.md 생성
cat > AGENTS.md << 'EOF'
# My Project

## Overview
Brief description

## Setup
Installation steps

## Standards
Coding guidelines
EOF

# 2. Codex 연결
codex init

# 3. 첫 작업
codex "Add health check endpoint"
```

---

### 3. 피드백 루프

```
작업 요청
  ↓
Codex 실행
  ↓
결과 검토
  ↓
피드백 제공
  ↓
AGENTS.md 업데이트 (필요 시)
```

---

## 🔮 미래

### 로드맵 (예상)

1. **더 긴 컨텍스트**: 더 큰 코드베이스 이해
2. **더 나은 추론**: 복잡한 문제 해결
3. **더 많은 통합**: 더 많은 도구와 연동
4. **멀티모달**: 디자인 → 코드, 스크린샷 → UI

---

## 📚 관련 문서

1. **[README.md](README.md)** - Harness Engineering 개요
2. **[EXECUTION-PLANS.md](EXECUTION-PLANS.md)** - 복잡한 작업 계획
3. **[AGENTS-MD.md](AGENTS-MD.md)** - AGENTS.md 포맷 가이드
4. **[AARDVARK.md](AARDVARK.md)** - Codex Security (보안 에이전트)

---

## 🔗 공식 리소스

- **Codex 웹사이트**: https://openai.com/codex/
- **OpenAI 플랫폼**: https://platform.openai.com/
- **AGENTS.md 포맷**: https://agents.md/

---

**마지막 업데이트**: 2026-03-11  
**출처**: [OpenAI Codex](https://openai.com/codex/)
