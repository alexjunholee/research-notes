# 29장 문장 구조와 독자 기대

그림과 표를 아무리 잘 만들어도 그 사이를 잇는 영어 문장이 엉키면 독자는 논리 흐름을 놓친다. 영어 논문이 잘 읽히지 않는다고 느끼면 대개 어휘부터 바꾸려 들지만, [Gopen & Swan 1990](https://www.americanscientist.org/blog/the-long-view/the-science-of-scientific-writing)은 문제의 뿌리를 다른 곳에서 찾았다. 흔히 과학 글이 어려운 까닭을 복잡한 개념과 데이터, 분석 탓으로 돌린다. 하지만 실제로 더 큰 원인은 정보를 문장의 어느 자리에 배치했느냐에 있다고 보았다. 독자가 기다리는 위치에 그 정보를 놓기만 하면, 내용을 억지로 단순화하지 않고도 글이 한결 또렷해진다.

앞서 [12장 §12.1](./chapter_12_reader_expectations_diagnosis.md)에서 보았듯, 두 저자는 글의 질을 높이면 생각의 질까지 함께 높아진다고 강조했다. 실제로 논문 말미에서 URF/ATPase 단락을 뺀 나머지 예문을 손보던 중, 처음에는 원문 구조에 가려 보이지 않던 개념의 빈틈이 드러났다고 적었다. 문장 구조를 다듬는 작업은 곧 자신의 논리를 점검하는 과정이기도 하다.

물론 독자 기대에서 이끌어 낸 원칙을 절대적인 규칙으로 삼지는 말라는 단서도 달았다. 특별한 효과를 노린다면 어떤 기대든 일부러 어길 수 있기 때문이다. 다만 평소에 대부분의 문장에서 이 기대를 충실히 따라 두어야, 정작 원칙을 깬 대목에 이르렀을 때 독자도 실수가 아닌 의도적인 강조로 알아챈다.

---

## 29.1 문장 안의 자리와 동사 살리기

문장을 직접 쓸 때는 정보가 놓이는 앞뒤 자리와 중심 동사의 쓰임을 함께 챙겨야 한다. Gopen과 Swan이 논문 끝에 정리한 일곱 가지 원칙 중 네 가지는 이미 [12장 §12.2](./chapter_12_reader_expectations_diagnosis.md)에서 진단 1–4로 살펴보았다. 바로 stress position, topic position, 주어와 동사의 거리, 이미 나온 정보와 새 정보의 순서다.

**이어 줄 말은 앞에, 핵심은 끝에 둔다.** 앞 문장을 받는 구정보가 첫머리를 열고, 독자가 기억할 신정보가 문장을 닫아야 초점이 흐려지지 않는다.

> ❌ The proposed method achieves 14% improvement in this paper.
>
> ✓ In this paper, the proposed method improves accuracy by 14%.

고친 문장에서는 앞 문장과 이어 주는 "in this paper"를 문장 맨 앞 topic position으로 보내고, 독자가 기억해야 할 핵심 수치인 14%를 문장 끝 stress position에 두었다. 여기서 14%는 어순 차이를 보여 주려고 지어낸 수치다.

**행위는 동사로 쓴다.** 문장의 앞뒤 자리뿐 아니라 중심 동사의 선택도 가독성을 좌우한다. 핵심 행위를 명사로 눌러 담지 말고 동사 자리에 직접 올려야 문장에 힘이 실린다. 동사 자리가 비면 문장 전체가 느슨해지기 쉽다.

> ❌ We performed an evaluation of the algorithm on KITTI.
>
> ✓ We evaluated the algorithm on KITTI.

첫 문장에서는 별다른 뜻이 없는 `performed`가 동사 자리를 꿰찬 탓에, 진짜 행위인 `evaluation`이 명사구 안에 묻혀 버렸다.

---

## 29.2 한 문장에 하나의 핵심 생각만 담기

문장 안의 자리를 잡았다면, 한 문장이 감당하는 정보의 무게도 가늠해야 한다. Gopen과 Swan은 크기와 상관없이 글의 단위 하나가 오직 한 가지 일을 하거나 한 가지 요점만 전해야 한다고 말한다. 문장도 예외가 아니다.

stress position에 놓일 만큼 무게감 있는 정보가 한 문장에 둘 이상 겹쳤다면 두 문장으로 나누는 편이 안전하다. 물론 문장을 길게 이어 써야 할 때도 있는데, 이때는 쌍점(`:`)이나 쌍반점(`;`)으로 두 번째 stress position을 열어 줄 수 있다. 두 저자 역시 URF/ATPase 단락을 고치면서 쌍반점을 활용해 두 번째 강조 자리를 만들었다. 이때 쌍점과 쌍반점 모두 바로 앞자리에 강조할 만한 핵심 정보가 놓여야 제 역할을 하며, 특히 쌍반점은 앞 절이 독립된 한 문장을 이루어야 한다.

---

## 29.3 한국어로 생각하고 영어로 쓸 때 생기는 함정

Gopen과 Swan은 미국 전문 글쓰기를 염두에 두고 원칙을 정리했다. 한국어 모어 화자가 한국어 문장 구조대로 생각하고 영어로 옮길 때는, 일반적인 배치 실수에 더해 네 가지 함정에 빠지기 쉽다.

**동사를 문장 끝으로 미루는 습관.** 한국어는 서술어가 문장 맨 뒤에 오기 때문에, 그 어순 그대로 영어 문장을 쓰면 주어와 동사 사이가 한없이 벌어진다.

> ❌ The proposed method, which combines geometric ICP with a learned residual network trained on \(N\) sequences from benchmark \(B\), reduces ATE on the benchmark.
>
> ✓ The proposed method reduces ATE on benchmark \(B\). It combines geometric ICP with a learned residual network trained on \(N\) sequences.

주어 바로 뒤에 동사를 붙여 문장의 뼈대를 먼저 세우고, 수식어나 부연 설명은 다음 문장으로 넘기면 읽는 호흡이 한결 자연스럽다.

**"은/는"을 영어 topic position과 혼동하는 습관.** 한국어 조사 "은/는"은 새 주제를 내세울 때도 쓰지만 대조를 나타낼 때도 쓴다. 반면 영어의 topic position은 어디까지나 앞 문장과 맥락을 이어 주는 자리다. 이 차이를 놓치면 단순히 화제를 바꾸는 문장에서도 대조의 뜻을 끌어온다. 뚜렷이 대조할 대상이 없는데도 단락 첫머리에 습관처럼 "On the other hand"를 붙이는 실수가 여기서 나온다. 이 첫머리에는 앞 내용을 이어받는 말을 두어야 흐름이 끊기지 않는다.

**행위를 명사로 바꾸는 습관.** "~의 수행", "~의 분석" 같은 한국어 학술 표현을 직역하면 영어로 `the performance of`, `the analysis of` 같은 명사구가 되기 일쑤다. 핵심 행위가 드러나야 할 자리라면 동사가 명사 뒤에 숨지 않았는지 살펴야 한다. 개념 자체를 가리키는 명사는 그대로 두되, 동작을 가리는 명사만 동사로 되살린다.

**there 구문을 남발하는 습관.** 문장을 "there are several methods that …"로 열면 정작 문장 첫머리에 아무런 지시 대상이 서지 않는다. 앞 내용과 이어 줄 topic position이 텅 빈 채, `several methods`만 문장 한가운데에 덩그러니 놓이기 때문이다. 대신 "Prior work explores several methods …"로 시작하면 `prior work`가 자연스럽게 앞 맥락을 이어받는다.

머릿속에서 한국어 어순 그대로 영어로 옮기지 말고, 영어 문장의 자리에 맞춰 뼈대부터 다시 세워야 한다. 앞 내용과 이어지는 구정보는 topic position에, 독자가 힘주어 읽을 새 정보는 stress position에 두는 기준만 세워 두어도 한국어 어순의 간섭이 눈에 띄게 줄어든다.

---

## 29.4 자기 문장 점검하기

단락 하나를 다 쓰고 나면 두 가지 방법으로 문장을 점검한다.

**문장 첫머리와 끝을 뽑아 보기.** [21장 §21.5](./chapter_21_paragraph_flow.md)에서 다룬 '두 줄 뽑기'를 직접 적용해 본다. 문장 첫머리를 모아 놓은 줄에 앞 문장과 무관한 새 명사구만 잇달아 나온다면 흐름의 고리가 끊겼다는 신호다. 반대로 끝 줄에 "this paper", "the proposed method", "our approach" 같은 상투구가 몰려 있다면 강조할 핵심 정보를 문장 뒤로 옮겨야 한다.

**소리 내어 읽기.** 주어와 동사가 멀어지거나 구조가 꼬인 문장은 눈으로 훑을 때는 넘어가도 입으로 읽어 보면 금세 숨이 막힌다. Knuth가 *Mathematical Writing*에서 강조한 대목도 같다. 문장에는 리듬이 있으니 매끄럽지 않으면 고치라고 권하며, 학생 답안을 평할 때도 "소리 내어 읽어 보라(Read your words aloud to yourself)"고 당부했다.

Gopen과 Swan이 URF/ATPase 단락을 고친 실제 사례는 [URF/ATPase 단락 개작 발췌](./excerpts/excerpt_03_gopen_swan_urf_rewrite.md)에 원문과 줄별 분석으로 실려 있다. 개작 전후를 나란히 읽어 보면 감이 훨씬 빨리 잡힌다.

일반 산문에서 독자가 기대하는 자리가 있듯, 수식과 정리가 들어가는 문장에도 지켜야 할 문법과 리듬이 있다. 수식과 증명 역시 일반 산문의 문맥 안에 매끄럽게 녹여 내야 한다([30장](./chapter_30_math_and_proofs.md)).

---

**출처.** [Gopen & Swan 1990](https://www.americanscientist.org/blog/the-long-view/the-science-of-scientific-writing) — stress position, topic position, 주어와 동사의 거리, 이미 나온 정보와 새 정보의 순서, 행위를 동사로 쓰기, 한 단위에 한 가지, 원칙을 규칙으로 여기지 말라는 단서. 소리 내어 읽기는 [Knuth, Larrabee, Roberts 1989](https://www-cs-faculty.stanford.edu/~knuth/klr.html) §1 point 7과 §5.

다음: [30장 수식·정리·증명 쓰기](./chapter_30_math_and_proofs.md)
