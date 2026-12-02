# 20장 주장을 담은 소제목과 요약이 아닌 결론

논문 본문을 처음부터 끝까지 정독하지 않고 소제목만 훑은 뒤 그림으로 내려가거나 결론부터 확인하는 독자가 적지 않다. 19장에서 살핀 C-C-C 구조가 단락과 섹션을 받치는 뼈대라면, 소제목과 결론은 그 뼈대에 담긴 핵심 주장을 독자에게 곧장 전한다. 이런 독자에게도 논문의 중심 메시지가 닿으려면 소제목 자체에 주장이 실려 있어야 한다. 결론 또한 단순 요약으로 끝나서는 안 된다.

---

## 20.1 소제목에 주장이 필요한 이유

원고를 훑어 읽는 독자의 시선은 본문 문단보다 소제목과 그림 캡션에 먼저 닿는다. 이 독자에게 "Loop Closure Experiments"라는 소제목은 실험 주제만 알려 줄 뿐 아무런 판단도 전하지 않는다. 같은 자리에 "Loop closure recall improves 14% with multi-scale BEV"라고 적으면 단 한 줄만으로 핵심 결과를 전할 수 있다. 여기서 든 14%와 아래 표의 수치는 모두 소제목 문형을 보여 주려고 만든 가상의 값이다.

[Whitesides 2004](https://onlinelibrary.wiley.com/doi/10.1002/adma.200400767)는 2.3절에서 되도록 구체적이고 정보가 풍부한 소제목을 달라고 권한다. Results & Discussion을 주요 주제별로 나누어 굵은 소제목을 달면 구성이 분명해지고, 독자도 관심 있는 대목을 금방 찾아 읽을 수 있기 때문이다. 그가 든 예에서 "The Rate of Self-Exchange Decreases with the Polarity of the Solvent"는 "Measurement of Rates"보다 길다. 그 대신 독자에게 훨씬 실속 있는 정보를 건넨다.

[Mensh & Kording 2017](https://doi.org/10.1371/journal.pcbi.1005619)의 rule 7도 같은 방향을 짚는다. 결과가 주장을 받치는 논리 흐름이 드러나게 Results의 소제목을 이어지는 서술문으로 쓰라는 지침이다. 이렇게 소제목을 짜 두면 독자가 위에서 아래로 소제목만 훑고도 논문 전체의 논지를 자연스럽게 따라갈 수 있다.

물론 "Network Architecture"나 "Ablation Study" 같은 주제형 소제목은 분야에서 관행처럼 쓰여 낯설지 않다. Whitesides의 예시에도 "Synthesis of Alkane Thiols"처럼 주제만 밝힌 소제목이 섞여 있다. 다만 결과를 보고하는 섹션이라면 주제어로 남겨 두기 전에 그 절의 주장을 문장으로 담을 수 있는지 먼저 따져 본다.

---

## 20.2 주장 없는 소제목 고쳐 쓰기 5가지 사례

주제만 적힌 소제목을 주장이 실린 문장으로 바꿀 때 문장 구조가 어떻게 달라지는지, 로보틱스 논문에서 흔히 마주치는 다섯 쌍을 나란히 놓고 비교한다.

| Before (topic) | After (claim) |
|---|---|
| Loop Closure Experiments | **Loop closure recall improves 14% with multi-scale BEV** |
| Ablation Study | **Removing geometric prior degrades RTE by 38% on KITTI-08** |
| Comparison with Baselines | **Our method matches LIO-SAM accuracy at 1/3 the runtime** |
| Network Architecture | **A two-branch encoder separates appearance from geometry** |
| Dataset and Metrics | **We evaluate on KITTI-360 and VIVID with rotation/translation error** |

오른쪽 After 열의 다섯 줄에는 모두 동작을 나타내는 동사와 그 대상이 또렷이 살아 있다. "improves 14%"와 "degrades RTE by 38%"는 성능 변화를 수치로 보여 준다. "matches LIO-SAM accuracy at 1/3 the runtime"은 비교 결과를 한 줄에 압축한다. "separates appearance from geometry"처럼 작동 원리를 동사로 곧장 드러낼 수도 있다. 반면 동사 없이 명사구만 남으면 소제목은 어떤 결론도 전하지 못한 채 주제 이름표에 그치고 만다.

---

## 20.3 주장형 소제목 작성 3단계

주장을 담은 소제목은 머릿속에서 단번에 뽑아내려 하기보다 본문 결론을 압축하는 절차를 거쳐 만드는 편이 깔끔하다.

1. 해당 섹션 본문에서 내리는 핵심 결론을 평서문 한 문장으로 적는다.
2. 주어-동사-목적어가 분명히 드러나도록 문장을 다듬고, 명사를 여럿 붙여 만든 수식 구절은 전치사 등으로 관계를 풀어 준다. Whitesides 역시 3절 "Some Points of Style"에서 명사를 형용사처럼 앞세워 붙이지 말라고 권한다. "ATP formation" 대신 "formation of ATP"로 쓰는 것이 그가 든 예다.
3. 학회 템플릿의 단 폭 안에서 가급적 한 줄에 들어오도록 군더더기를 덜어 낸다. 초안은 60–80자 안팎으로 잡되 절대적인 길이 규칙으로 보지는 않는다. 글자 수에 매이기보다 주장이 온전히 담기는지, 같은 층위의 소제목끼리 형식이 나란히 맞는지부터 살핀다.

이 다듬기 작업은 [17장](./chapter_17_outline_first.md)에서 나눈 아웃라인 반복 가운데 4–5회차에서 하는 편이 좋다. 1–3회차에서는 소제목을 임시 표지로 남겨 두었다가, 본문의 결론이 단단히 선 뒤에 이를 소제목으로 압축해 확정하면 수정이 덜 꼬인다.

---

## 20.4 결론은 요약이 아니다

소제목이 각 절의 주장을 독자 시선 앞으로 내세운다면, 논문 말미의 Conclusions는 연구 전체에서 얻은 해석과 함의를 밝혀 글을 끝맺는다. 그런데 Conclusions 섹션에서 가장 자주 보이는 결함은 Results의 수치를 그대로 다시 늘어놓는 일이다. "In summary, we showed A, B, and C."로 시작하는 Conclusions는 독자가 초록과 Results에서 이미 읽은 정보를 되풀이할 뿐이어서 새 통찰을 주지 못한다.

Whitesides는 2.2절에서 아웃라인 내용을 Introduction, Results and Discussion, Conclusions 세 부분으로 나눈다. 이때 Conclusions가 답해야 할 질문으로 다음 네 가지를 꼽았다.

"What does it all mean? What hypotheses were proved or disproved? What did I learn? Why does it make a difference?"

연구 결과가 전체적으로 무슨 의미를 갖는지, 어떤 가설이 입증되거나 반증되었는지, 무엇을 배웠는지, 왜 차이를 만드는지 묻는 질문들이다.

이어지는 2.3절에서 그는 Conclusions가 말 그대로 결론다운 맺음이어야 하며, 한층 깊은 분석을 보태 연구의 의의를 분명히 밝혀야 한다고 강조한다. Results에 실린 내용은 특별히 힘주어 짚어야 할 대목이 아니라면 되풀이하지 않는다. 대신 아웃라인 단계에서 결론을 짧은 구나 문장의 목록으로 먼저 추려 둔다.

실제 분량은 논문 구조에 따라 달라진다. Discussion 섹션이 별도로 마련된 논문은 해석과 한계를 앞에서 이미 다루었기 때문에 Conclusions를 짧게 쓸 수 있다. 간략한 요점 3–5개 정도로 시작해 학회 형식과 기여의 수에 맞춰 조정하면 된다. 반면 Discussion 없이 곧장 Conclusions로 이어지는 형식이라면, 그 몫까지 여기서 함께 풀어야 하므로 호흡이 길어진다.

---

## 20.5 흔한 실수

초고를 손보고도 끝까지 남기 쉬운 실수가 두 가지 있다.

- **Conclusions에 future work 한 줄만 얹기** — 연구에서 무엇을 배웠고 왜 중요한지 짚는 분석이 빠져 있다. 향후 과제는 그 분석과 의의를 밝힌 뒤에 덧붙이는 편이 자연스럽다.
- **같은 층위의 소제목 길이가 들쭉날쭉하기** — 한 섹션 안에 10자짜리 소제목과 90자짜리 소제목이 뒤섞이면 훑어 읽는 리듬이 끊어진다. 짧은 표제와 긴 문장이 섞이지 않도록 길이 편차를 줄여 시각적 균형을 맞춘다.

원고를 다듬은 뒤에는 본문을 잠깐 가리고 소제목 목록과 Conclusions 문단만 따로 떼어 읽어 본다. 그 몇 줄만 차례로 읽어도 논문의 중심 주장과 연구 의의가 곧장 잡힌다면 소제목과 결론이 제 역할을 해낸 것이다.

---

**출처.** [Whitesides 2004](https://onlinelibrary.wiley.com/doi/10.1002/adma.200400767) 2.2절(Conclusions에 들어갈 질문), 2.3절(정보가 담긴 소제목, 요약이 아닌 결론), 3절(명사를 형용사로 쓰지 않기). [Mensh & Kording 2017](https://doi.org/10.1371/journal.pcbi.1005619) rule 7(서술문 소제목). 로보틱스 소제목 다섯 쌍과 그 수치는 설명용으로 지어낸 예시다.

다음: [21장 문단 흐름](./chapter_21_paragraph_flow.md)