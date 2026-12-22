# 이야기치료 · michell.ai

![michell.ai](assets/icon.png)

이야기치료(Narrative Therapy) 관점으로 한국어 자기성찰 대화를 돕는 Claude 플러그인입니다. 상담가이자 교육자인 김도연(Kim Doyoun)이 상담 현장의 경험을 바탕으로 만들었습니다.

A Korean-language self-reflection plugin for Claude, based on the principles of narrative therapy. Created by Kim Doyoun (michell.ai), a counselor and educator in South Korea.

## 할 수 있는 일

- **문제에 이름 붙이기(외재화):** "나는 원래 이래"를 "그것이 나를 찾아올 때"로 옮겨, 문제와 나 사이에 거리를 만듭니다.
- **인생 그래프(라이프라인):** 기억나는 사건과 그때의 감정 점수(-5~+5)로 삶의 굴곡과 전환점을 살펴봅니다.
- **정체성 나무:** 삶을 이루는 사람, 일, 장소를 통해 나의 가치와 강점을 내 말로 정리합니다.
- **이야기 다시쓰기:** 대화에서 찾은 장면과 가치로, 내가 살고 싶은 이야기를 엮습니다.
- **대화 속에 비친 나:** 이야기가 쌓이면 대화에서 보인 당신의 모습을 들려주고 "제 이해가 맞나요?"라고 확인합니다. 최종 의미는 당신이 정합니다.
- **자기 선언문과 정리 카드:** 대화를 내 말로 매듭짓습니다.

## 시작하는 방법

입력창에 `/` 를 입력하면 아래 메뉴가 나타납니다. 원하는 활동을 고르면 바로 시작합니다.

| 메뉴 | 하는 일 |
|---|---|
| `이야기-나누기` | 요즘 마음을 차지하는 이야기 나누기 |
| `인생그래프` | 인생 그래프 그리기 |
| `정체성나무` | 정체성 나무 그리기 |
| `이야기-다시쓰기` | 살고 싶은 이야기 다시쓰기 |

무엇을 입력하든 첫 응답에서 이 네 가지 메뉴를 안내해 드립니다. 번호를 고르거나, 떠오르는 이야기를 바로 꺼내셔도 됩니다.

## 사용 예시

- "요즘 자꾸 화가 나요"
- "내 인생 그래프를 그려 보고 싶어요"
- "나는 어떤 사람인지, 정체성 나무를 그려 보고 싶어요"

## 꼭 알아 두실 점

- 이 플러그인은 **자기성찰 도구**이며, 의학적 진단, 치료, 전문 심리상담을 대신하지 않습니다.
- AI가 만든 응답은 부정확하거나 상황에 맞지 않을 수 있습니다. 내용은 스스로 판단해 활용해 주세요.
- **지금 마음이 많이 힘들거나 안전이 걱정된다면** 플러그인을 쓰지 말고 바로 연락해 주세요. 자살예방상담전화 **109**, 정신건강위기상담전화 **1577-0199**, 긴급 상황은 **112 / 119** (대한민국). 다른 나라에서는 현지 긴급번호로 연락해 주세요.

## 데이터와 동작

이 플러그인은 스킬(지침)과 참고 문서만으로 이루어져 있습니다. 외부 서버나 MCP 서버에 연결하지 않으며, 대화 내용을 따로 수집하거나 전송하지 않습니다. 대화는 Claude 안에서 이루어지고 Anthropic의 개인정보 처리방침을 따릅니다.

## 구성

| 파일 | 내용 |
|---|---|
| `skills/narrative-therapy/SKILL.md` | 대화 원칙과 진행 절차 |
| `commands/` | 시작 메뉴 4가지 (이야기-나누기, 인생그래프, 정체성나무, 이야기-다시쓰기) |
| `skills/narrative-therapy/references/practice-guide.md` | 단계별 실무 가이드 |
| `skills/narrative-therapy/references/questions.md` | 질문 모음 |
| `skills/narrative-therapy/references/externalization-example.md` | 외재화 대화 예시(가상 사례) |

## 참고한 문헌

- Michael White & David Epston, *Narrative Means to Therapeutic Ends* (1990)
- Michael White, *Maps of Narrative Practice* (2007)
- 김번영, 『이야기치료의 원리와 실제』(학지사)

## 문의

- 지원 페이지: https://human.wordpressjournal.com/michell-ai/
- 개인정보 처리방침: https://human.wordpressjournal.com/michell-ai-privacy/
- 이용약관: https://human.wordpressjournal.com/michell-ai-terms/

## 라이선스

이 저장소의 지침과 문서는 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) 라이선스를 따릅니다. 출처(michell.ai, 김도연)를 밝히면 비영리 목적으로 공유할 수 있으며, 수정본 배포와 상업적 이용은 허용하지 않습니다.

by michell.ai
