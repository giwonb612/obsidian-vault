---
title: Obsidian 소개
tags: [obsidian, 도구, 노트앱, 지식관리, PKM]
aliases: [옵시디언, obsidian-guide]
date: 2026-04-15
status: draft
---

# Obsidian 소개

> [!abstract] 요약
> Obsidian은 로컬 마크다운 파일 기반의 **개인 지식 관리(PKM)** 도구입니다. 인터넷 없이도 동작하며, 노트 간 링크를 통해 생각을 네트워크처럼 연결합니다.

---

## Obsidian이란?

==Obsidian==은 마크다운(`.md`) 파일을 기반으로 하는 노트 앱입니다. 단순한 노트 앱이 아니라 **두 번째 뇌(Second Brain)** 를 만드는 도구입니다.

```mermaid
graph TD
    A[아이디어] --> B[노트 작성]
    B --> C{Obsidian Vault}
    C --> D[링크 연결]
    C --> E[태그 분류]
    C --> F[그래프 시각화]
    D --> G[지식 네트워크]
    E --> G
    F --> G
```

**핵심 철학**

- 모든 데이터는 **로컬 파일**로 저장 (클라우드 종속 없음)
- 순수 마크다운 형식 → 어떤 에디터로도 열 수 있음
- 노트 간 `[[wikilink]]`로 지식을 ==그물처럼 연결==

---

## 다운로드 및 설치

> [!info] 공식 다운로드
> [https://obsidian.md/download](https://obsidian.md/download) 에서 무료로 다운로드할 수 있습니다.

| 플랫폼 | 설치 방법 |
|--------|----------|
| macOS | `.dmg` 다운로드 후 설치, 또는 `brew install --cask obsidian` |
| Windows | `.exe` 인스톨러 실행 |
| Linux | `.AppImage` 또는 `.deb` 패키지 |
| iOS / Android | App Store / Google Play에서 "Obsidian" 검색 |

> [!tip] Homebrew 사용자
> ```bash
> brew install --cask obsidian
> ```
> 이미 설치되어 있다면 `brew upgrade --cask obsidian` 으로 업데이트.

---

## 핵심 개념

### Vault

Vault는 Obsidian의 **작업 공간**입니다. 일반 폴더이며, 그 안의 `.md` 파일이 곧 노트입니다.

> [!example] 이 문서의 Vault 경로
> `~/obsidian/` → 현재 이 파일이 위치한 곳

### 내부 링크 (Wikilink)

노트 간 연결의 핵심입니다. Obsidian이 파일 이름이 바뀌어도 **자동으로 링크를 업데이트**합니다.

```markdown
[[다른 노트 이름]]              기본 링크
[[다른 노트 이름|표시할 텍스트]] 별칭 사용
[[다른 노트#섹션 이름]]          특정 섹션으로 이동
![[이미지.png]]                 이미지 임베드
![[다른 노트]]                  노트 전체 임베드
```

### 그래프 뷰

모든 노트와 링크를 **시각적 네트워크**로 표시합니다. `Ctrl/Cmd + G` 로 열 수 있습니다.

### Properties (Front Matter)

노트 상단의 YAML 블록으로 메타데이터를 관리합니다.

```yaml
---
title: 노트 제목
tags: [태그1, 태그2]
date: 2026-04-15
status: draft  # draft / in-progress / done
---
```

---

## Callout 블록 예시

Obsidian에서 정보를 강조하는 방법:

> [!note] 일반 노트
> 기본적인 메모나 참고사항에 사용합니다.

> [!tip] 팁
> 유용한 꿀팁을 강조할 때 사용합니다.

> [!warning] 주의
> 실수하기 쉬운 부분이나 주의사항을 표시합니다.

> [!danger] 위험
> 중요한 경고나 돌이킬 수 없는 작업에 사용합니다.

> [!success] 완료
> 작업 완료나 성공 상태를 나타냅니다.

---

## Claude Code 연동 스킬

Claude Code와 함께 설치한 5가지 Obsidian 스킬:

| 스킬 | 역할 |
|------|------|
| `obsidian-markdown` | OFM 문법으로 노트 작성 |
| `obsidian-cli` | CLI로 Obsidian vault 직접 제어 |
| `obsidian-bases` | `.base` 파일로 DB형 뷰 생성 |
| `defuddle` | 웹 페이지를 마크다운으로 변환해 저장 |
| `json-canvas` | `.canvas` 파일로 시각적 지식 그래프 생성 |

> [!tip] Claude Code에서 활용하기
> 대화 중에 "이 내용을 Obsidian 노트로 저장해줘" 라고 하면
> `obsidian-markdown` 스킬이 자동으로 적용되어 OFM 형식으로 작성합니다.

---

## 시작하기 팁

> [!tip]- 처음이라면 이렇게 시작하세요 (클릭하면 펼쳐집니다)
> 1. `~/obsidian/` 폴더를 Obsidian에서 vault로 열기
> 2. 첫 번째 노트를 만들고 `[[` 를 입력해 링크 연결 경험하기
> 3. `Cmd + G` 로 그래프 뷰 열어보기
> 4. Community Plugin에서 `Dataview`, `Templater` 설치 추천

> [!warning] 동기화 주의
> iCloud나 Dropbox와 함께 사용할 경우, 동기화 충돌이 발생할 수 있습니다.
> Obsidian 공식 [[Obsidian Sync]] 또는 Git 기반 동기화를 권장합니다.

---

*작성일: 2026-04-15 | 관련: [[Obsidian Bases 활용법]] · [[JSON Canvas 가이드]] · [[Defuddle로 웹 클리핑하기]]*
