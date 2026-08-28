# plate-lock-vfx-prompt-ko

원본 영상은 잠그고, 지정한 부분만 바꾸는 영상 VFX 프롬프트 스킬입니다.

## 큰 그림

```text
원본 영상
   ↓
바꿀 것 / 지킬 것 / 금지할 것 분리
   ↓
충돌 검사 + 시간·카메라·공간 고정
   ↓
한국어 마스터 프롬프트 + 영어 실행 프롬프트 + 검수표
```

대표적인 충돌도 먼저 찾아냅니다.

```text
“철로는 그대로” + “레일 파편과 크레이터 생성”
                         ↓
          둘 중 무엇을 허용할지 확인
```

## 호환성

핵심 파일은 [Agent Skills 공개 규격](https://agentskills.io/specification)의 `SKILL.md` 형식을 사용합니다. 동일한 스킬 내용을 Codex와 Claude Code가 함께 읽을 수 있습니다. `agents/openai.yaml`은 Codex용 화면 메타데이터이며 Claude Code의 핵심 동작에는 필요하지 않습니다.

## 구성

```text
SKILL.md
agents/openai.yaml
references/prompt-schema.md
references/physics-and-conflicts.md
references/examples.md
docs/index.html
```

## 설치

### Codex

```powershell
git clone https://github.com/ddokkang2/plate-lock-vfx-prompt-ko.git "$env:USERPROFILE\.codex\skills\plate-lock-vfx-prompt-ko"
```

호출 예시:

```text
$plate-lock-vfx-prompt-ko 이 영상에서 인물과 카메라는 유지하고 배경 건물만 붕괴시켜줘.
```

### Claude Code

```powershell
git clone https://github.com/ddokkang2/plate-lock-vfx-prompt-ko.git "$env:USERPROFILE\.claude\skills\plate-lock-vfx-prompt-ko"
```

호출 예시:

```text
/plate-lock-vfx-prompt-ko 이 영상에서 인물과 카메라는 유지하고 배경 건물만 붕괴시켜줘.
```

Claude Code는 개인 스킬을 `~/.claude/skills/<skill-name>/SKILL.md`에서 읽습니다. 자세한 내용은 [Claude Code 공식 Skills 문서](https://code.claude.com/docs/en/slash-commands)를 참고하세요. OpenAI Skills도 Agent Skills 공개 규격을 따르며 Codex에서 사용할 수 있습니다. 자세한 내용은 [OpenAI Skills 안내](https://help.openai.com/en/articles/20001066)를 참고하세요.

## 업데이트

설치한 폴더에서 다음 명령을 실행합니다.

```powershell
git pull
```

## 버전 규칙

- `1.0.0`: 최초 공용 버전
- 버그 수정: `1.0.1`
- 호환 기능 추가: `1.1.0`
- 출력 규칙이 크게 바뀌는 변경: `2.0.0`

릴리스 버전은 `SKILL.md`의 `metadata.version`, Git 태그, `CHANGELOG.md`를 함께 맞춥니다.

## 범위

이 스킬은 프롬프트를 작성합니다. 실제 영상을 생성하거나 프레임 정확성을 보장하지 않습니다. 생성 결과는 카메라 드리프트, 인물 변형, FX 트래킹, 오클루전, 플리커와 타이밍을 별도로 검수해야 합니다.

## License

MIT
