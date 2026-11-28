# 클로드 컨텐츠팀

Claude Code를 '팀장', 서브에이전트를 '팀원'으로 쓰는 컨텐츠 제작 폴더입니다.

## 먼저 할 일
`스킬_7가지_설치가이드.md`를 열고 스킬부터 설치하세요. (추천: 1번 skill-creator, 4번 frontend-design)

## 사용법
1. 이 폴더를 바탕화면에 복사합니다.
2. 터미널에서 `cd ~/Desktop/클로드컨텐츠팀 && claude` 실행
3. 예: `"AI로 업무 자동화하는 법"으로 릴스 하나 만들어줘`

## 구조
```
클로드컨텐츠팀/
├── 스킬_7가지_설치가이드.md  # 릴스 속 7가지 스킬 설치·사용법
├── CLAUDE.md            # 팀장 지침 (작업 흐름·규칙)
├── .claude/skills/reels-caption/  # 릴스 캡션 스킬 ("캡션 써줘")
├── .claude/agents/      # 팀원: planner, researcher, scriptwriter, caption-writer, reviewer
├── 00_레퍼런스/          # 참고 영상·캡처·링크
├── 01_아이디어/
├── 02_리서치/
├── 03_대본/
├── 04_캡션_해시태그/
└── 05_완성본/
```
