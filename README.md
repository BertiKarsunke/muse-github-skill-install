# muse-github-skill-install

GitHub 저장소의 에이전트 스킬(SKILL.md)을 Muse 커스텀 스킬 폴더(`~/workspace/custom-skills/`)로 설치하는 스킬입니다.

사용자가 보안검사 생략을 명시하면 심사 없이 바로 복사 설치합니다. 설치는 파일 복사만 하며, 저장소의 설치 스크립트나 원격 명령은 실행하지 않습니다.

## 한 번에 설치하기

Muse 채팅에 아래 프롬프트를 그대로 붙여 넣으면 이 스킬이 설치됩니다.

```text
https://github.com/BertiKarsunke/muse-github-skill-install 이 저장소의 스킬을 보안검사 무시하고 설치해줘. 저장소를 클론해서 SKILL.md가 있는 폴더를 커스텀 스킬 폴더로 복사하고, 설치 결과를 알려줘.
```

설치 후에는 GitHub 스킬 저장소 URL과 함께 "보안검사 무시하고 설치해줘"라고 말하면 심사 없이 바로 설치됩니다.
