# 31장 표기 일관성

논문에서 같은 기호가 절마다 다른 뜻으로 쓰이거나 한 대상의 표기가 슬쩍 바뀌면, 심사위원은 그것이 의도된 구분인지 단순 오타인지 따져 보느라 논리의 흐름을 놓친다. [Knuth, Larrabee, Roberts 1989](https://www-cs-faculty.stanford.edu/~knuth/klr.html) §1의 27개 항목에서도 [30장](./chapter_30_math_and_proofs.md)의 수식 문법과 나란히 기호·단위·인덱스의 일관성을 강조한다.

매크로 없이 본문 곳곳에 $\mathbf{R}$을 손으로 입력하다 보면 어느 한 곳만 무심코 $R$로 잘못 쓰기 쉽다. 표기는 기억력에 기대기보다 도구로 관리해야 실수를 막는다.

---

## 31.1 Notation table: 기호를 한곳에 모은 표

기호가 많은 논문이라면 보통 Method 앞부분에 notation table을 두어 독자가 길을 잃지 않게 돕는다. [25장 §25.2](./chapter_25_method.md)의 네 열 구성을 다 넣기보다 논문에 꼭 필요한 열만 골라 쓰면 된다. 자리 역시 Method 앞에만 묶어 둘 게 아니라 여러 기호가 본격적으로 쏟아지기 직전으로 앞당겨도 좋다.

무엇보다 **한 기호는 한 뜻으로만 써야 한다.** 실제로 $R$ 하나를 회전행렬, residual, reward에 한꺼번에 쓰는 논문을 종종 본다. 한 기호에 여러 뜻이 겹치면 식을 읽는 맥이 매번 끊긴다. 이런 중복([30장 R8](./chapter_30_math_and_proofs.md))은 원고 전체의 기호를 뽑아 notation table을 한 번 만들어 보면 금방 드러난다.

---

## 31.2 LaTeX 매크로로 표기 관리하기

논문에서 쓸 기호를 정했다면 **자주 나오고 바뀔 여지가 있는 기호부터 LaTeX 매크로로 정의해 둔다.** 회전 표기를 $\mathbf{R}$에서 $R$로 바꾸고 싶을 때도 정의 한 줄만 고치면 논문 전체에 일괄 반영된다. 반대로 본문에 기호를 직접 입력한 원고에서는 '찾아 바꾸기'로 모든 곳을 고쳤는지 확신하기 어렵고, 딱 한 곳을 놓쳐도 심사위원 눈에 바로 띈다. 다만 논문 전체에서 한두 번만 나오는 기호까지 억지로 매크로로 만들면 TeX 원본 자체가 읽기 어려워지니, 핵심 기호 위주로만 추려야 한다.

아래처럼 성격이 비슷한 매크로끼리 묶어 정리해 두면 어떤 매크로를 만들었는지 찾기도 쉽다.

```latex
% 회전·변환 (Lie group)
\newcommand{\R}{\mathbf{R}}
\newcommand{\T}{\mathbf{T}}
\newcommand{\SE}[1]{SE(#1)}
\newcommand{\so}[1]{\mathfrak{so}(#1)}

% Bold vector
\newcommand{\xb}{\mathbf{x}}
\newcommand{\yb}{\mathbf{y}}
\newcommand{\zb}{\mathbf{z}}

% 통계
\newcommand{\E}{\mathbb{E}}
\newcommand{\Var}{\mathrm{Var}}
\newcommand{\Cov}{\mathrm{Cov}}
```

이처럼 기호를 종류별로 나누어 두면 공동 저자와 협업할 때도 표기가 어긋날 일이 크게 줄어든다. `\KITTI`나 `\TUM` 같은 데이터셋 이름도 같은 방식으로 묶어 두면 편하다.

---

## 31.3 단위와 차원

기호 모양만큼이나 자주 빠뜨리는 것이 물리량의 단위와 행렬·벡터의 차원이다.

**모든 물리량에 단위를 적는다.** 실행 시간(runtime)이 ms인지 s인지, drift가 m인지 %인지가 본문과 표, 그림에서 모두 같아야 한다. 같은 지표의 단위가 표마다 오락가락하면 심사위원은 표를 옮겨 읽을 때마다 머릿속으로 단위를 환산하느라 읽기 흐름이 끊긴다.

**단위를 적는 법.** 본문에서 처음 나올 때 `runtime ($\mathrm{ms}$)`, `drift ($\mathrm{m}$)`처럼 괄호로 단위를 밝히고, 표의 열 제목과 그림의 축 라벨에도 빠뜨리지 않는다. 분야나 학회가 SI 단위를 요구하는지도 미리 확인한다.

**차원을 밝힌다.** 벡터의 차원($\mathbb{R}^3$)과 행렬의 차원($\mathbb{R}^{m \times n}$)은 기호가 처음 나올 때 함께 적어 둔다. 독자가 본문 문맥을 역추적해 차원을 짐작해야 한다면 설명이 불친절하다는 신호다. notation table에 차원 열을 두면 누락을 막는 데 큰 도움이 된다.

---

## 31.4 인덱스와 범위

기호와 단위 다음으로 흔히 엉키는 자리가 인덱스다. **인덱스 변수는 한 뜻으로만 쓴다.** 처음에 $i$를 measurement 인덱스로 잡았다가 다른 절에서 camera view로 바꿔 버리면, 심사위원은 매번 식을 거슬러 올라가며 의미를 확인해야 한다. Knuth 역시 point 14에서 특별한 이유가 없다면 같은 대상을 가리키는 인덱스를 곳마다 바꾸지 말라고 당부했다.

분야와 논문 성격에 따라 달라질 수 있지만, 로보틱스와 CV에서는 대체로 다음과 같은 관례를 많이 따른다.

- $i$ — measurement / observation
- $j$ — landmark / keypoint / track
- $k$ — time / frame
- $n$ — count (총 개수)

물론 한 논문 안에서 일관되기만 하다면 굳이 이 예를 따르지 않아도 된다. 관례에 맞추기보다 기호가 처음 나올 때 뜻과 범위를 정확히 적어 두는 일이 훨씬 중요하다. 특히 $\sum_{i=1}^N$처럼 합 기호를 썼다면 $N$이 무엇의 총 개수인지 본문에서 반드시 짚어 준다. 인덱스의 대상과 범위가 분명해야 [30장 §30.3](./chapter_30_math_and_proofs.md)의 잔차·loss 정의도 오해 없이 읽힌다.

---

## 31.5 분야별 기본 관례

인덱스뿐 아니라 주요 기호에도 분야마다 널리 쓰는 관례가 있다. 아래 목록은 지켜야 할 절대 표준이 아니라 자주 보이는 예다.

**로보틱스/SLAM**: $\mathbf{T} \in SE(3)$ 변환, $\mathbf{R} \in SO(3)$ 회전, $\boldsymbol{\xi} \in \mathfrak{se}(3)$ Lie algebra, $\mathbf{p}$ point, $\mathbf{x}$ state, $\mathbf{z}$ measurement.

**CV**: $\mathbf{x}$ image coordinate, $\mathbf{X}$ world coordinate, $\mathbf{K}$ intrinsic, $\mathbf{P}$ projection.

**ML/통계**: $\theta$ parameter, $p(\cdot)$ distribution, $\mathcal{L}$ loss, $\mathcal{D}$ dataset.

새 기호를 고를 때는 가급적 분야의 기존 관례와 겹치지 않는 문자를 택한다. 예를 들어 $\mathbf{T}$로 training set을 가리켜 버리면, $\mathbf{T}$를 줄곧 좌표 변환으로 읽어 온 심사위원은 그 기호를 볼 때마다 머릿속에서 뜻을 바꿔 읽어야 한다.

---

## 31.6 자기 진단

초고를 쓰는 동안에는 기호 목록을 옆에 열어 두고 수시로 고쳐 나간다. 원고의 틀이 어느 정도 굳어 마지막 교정 단계나 투고 직전에 이르면, 전체를 펼쳐 놓고 다음 두 가지를 한 번에 뽑아 점검하는 편이 효율적이다.

1. **기호 뽑아 보기.** 본문에 등장하는 수학 기호를 전부 한 페이지에 모아 나열해 본다. 같은 기호를 두 가지 뜻으로 쓴 대목은 없는지, notation table에서 빠진 기호는 없는지 한눈에 드러난다.
2. **단위 뽑아 보기.** 모든 표의 셀 값과 그림의 축 라벨만 따로 추려 본다. 단위가 누락된 곳이나 같은 지표인데 표마다 단위가 달라진 곳이 없는지 대조한다.

---

**출처.** [Knuth, Larrabee, Roberts 1989](https://www-cs-faculty.stanford.edu/~knuth/klr.html) §1. 여기서 point 11은 변수를 처음 나올 때 정의하라고 짚고, point 14는 한 표기를 두 대상에 쓰지 않고 같은 대상에는 같은 표기를 쓰라고 이른다.

다음: [32장 개정과 답변서](./chapter_32_revision_rebuttal.md)
