# clonamic-code

새 시스템을 만들거나 큰 리팩터링을 시작하기 전에 모듈 구조를 잡아 주는 플러그인이다.

## 왜 만들었나

구조를 정하지 않고 코드부터 쓰면 파일 하나가 여러 일을 떠안게 된다. 나중에 고칠 때도 어디까지 영향이 퍼지는지 파악하기 어렵다. 모듈을 왜 그렇게 나눴는지 근거가 남는 설계부터 세우려고 만들었다.

## 기능

- 현재 코드와 요구사항을 읽고 모듈을 나눌 기준과 근거를 정리한다.
- 모듈마다 맡을 역할과 입력·출력을 분명하게 적는다.
- 기존 코드를 옮겨야 할 때는 옮기는 순서까지 함께 잡는다.

## 장점

- 모듈을 나눈 근거가 남으므로 나중에 구조를 손볼 때 판단하기 쉽다.
- 작은 수정이나 단순한 구조 질문에는 끼어들지 않는다.

## 사용법

- Claude Code: `/plugin marketplace add clonamic/code` 후 `/plugin install clonamic-code@clonamic-code`
- Codex: `codex plugin marketplace add clonamic/code` 후 `codex plugin add clonamic-code@clonamic-code`
- Grok: `grok plugin install https://github.com/clonamic/code --trust`
- Antigravity: `git clone --depth 1 https://github.com/clonamic/code /tmp/clonamic-code && agy plugin install /tmp/clonamic-code`

설치한 뒤 채팅창에서 바로 설계를 요청하면 된다.

```text
결제 모듈을 어떻게 나눌지 설계해 줘
이 서버를 큰 틀에서 리팩터링하려는데 구조부터 잡아 줘
```

## 버전 기록

- v2.2.0: Antigravity 지원, 저장소를 clonamic/code로 옮김
- v2.1.0: 모듈 설계만 남기고 변경 규칙은 clonamic-harness로 이동
- v2.0.0: 코드 관련 기능을 역할별로 재구성
