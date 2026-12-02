# 좋은 서론은 질문 하나를 독자 앞에 놓는다

**출처**: He, Zhang, Ren, Sun, 2015 — Deep Residual Learning for Image Recognition, arXiv:1512.03385 → CVPR 2016

---

학계 전체가 당연하게 믿고 있던 전제를 정면으로 부정하면 독자의 저항을 부르기 쉽다. ResNet 논문은 기존의 통념을 공격하는 대신, 누구나 수긍할 만한 질문 하나를 독자 앞에 놓고 논문이 풀려는 문제를 자연스럽게 드러낸다.

## 발췌

초록 도입부는 문제의 핵심과 저자들의 해법을 군더더기 없는 두 문장으로 제시한다.

> Deeper neural networks are more difficult to train. We present a residual learning framework to ease the training of networks that are substantially deeper than those used previously.

이어지는 서론 두 번째 단락에서 고른 핵심 두 문장은 분야의 암묵적 가정을 하나의 질문으로 바꾸어 묻는다(참고문헌 번호는 생략했다).

> Driven by the significance of depth, a question arises: Is learning better networks as easy as stacking more layers? An obstacle to answering this question was the notorious problem of vanishing/exploding gradients, which hamper convergence from the beginning.

세 번째 단락에서는 그 장애물을 걷어 낸 자리에 드러난 뜻밖의 현상, 곧 degradation 문제를 짚는다.

> Unexpectedly, such degradation is not caused by overfitting, and adding more layers to a suitably deep model leads to higher training error, …

---

## 한국어 의역

신경망이 깊어질수록 학습이 더 어려워진다. 우리는 기존에 쓰던 것보다 훨씬 깊은 신경망도 수월하게 학습시킬 수 있는 잔차 학습 프레임워크(residual learning framework)를 제안한다.

망의 깊이가 중요해지면서 자연스레 질문 하나가 떠오른다. 더 좋은 신경망을 훈련하는 일이 그저 층을 더 많이 쌓는 것만큼 단순할까? 이 질문에 답하지 못하게 가로막은 것은 악명 높은 기울기 소실·폭발(vanishing/exploding gradient) 문제였다. 이 문제는 학습 초반부터 수렴을 방해한다.

그런데 정규화 초기화(normalized initialization)와 중간 정규화 층(intermediate normalization layer) 덕분에 이 장애가 대체로 해소되면서 수십 층짜리 망도 수렴하기 시작했다. 그러자 이번에는 성능 저하(degradation)라는 전혀 다른 문제가 드러났다. 망이 깊어질수록 정확도가 포화 상태에 이르더니 이내 급격히 떨어진다. 뜻밖에도 이러한 저하는 과적합(overfitting) 때문이 아니었다. 이미 적당히 깊은 모델에 층을 더 얹으면 오히려 학습 오차(training error) 자체가 높아졌다.

---

## 분석 — 왜 이 표현이 좋은가

ResNet 서론의 강점은 분야가 당연하게 여기던 전제를 질문 하나로 바꾼 뒤, 그 답을 가로막은 장애물과 새로운 문제를 순서대로 짚어 나가는 데 있다. 저자들은 먼저 "Is learning better networks as easy as stacking more layers?"라고 묻는다. 층을 더 쌓기만 하면 더 나은 망을 얻을 수 있는가라는 물음이다. 바로 다음 문장에서는 그 질문에 답하지 못했던 이유로 vanishing/exploding gradient를 든다. 이 장애물이 normalization 기법으로 대체로 해결된 뒤에야 비로소 degradation 문제가 드러났다고 서술한다.

**질문 → 기존의 장애물 → 장애물 해소 뒤에 드러난 새로운 문제**로 이어지는 이 세 단계에는 논리적 비약이 없다. 독자는 서론 둘째·셋째 단락을 지나며 논문이 해결하려는 문제가 무엇인지 정확히 파악한다. 학계의 기본 가정을 정면으로 뒤집기 조심스러울 때일수록, 이처럼 질문으로 시작해 독자를 차근차근 설득하는 방식이 힘을 발휘한다.

degradation 현상을 기존의 익숙한 원인인 과적합(overfitting)과 분명히 분리해 낸 대목도 중요하다. 깊은 신경망의 테스트 정확도가 떨어지면 독자나 심사위원은 본능적으로 과적합을 먼저 의심한다. 저자들은 먼저 "Unexpectedly, such degradation is not caused by overfitting"이라고 선을 긋는다. 곧이어 제시하는 결정적 증거는 층을 더 쌓을수록 학습 오차(training error)까지 함께 올라간다는 점이다. 앞선 연구 [11, 42]에서도 같은 현상이 보고되었고, 자신들의 실험으로도 이를 재확인했다고 밝힌다. 학습 오차 자체가 높아진다는 근거가 있어야만 과적합과는 본질적으로 다른 문제임을 입증할 수 있기 때문이다.

기존 진단명과 현상을 떼어 놓은 덕분에, 저자들은 이어지는 단락에서 이를 최적화 문제로 재정의한다. "not all systems are similarly easy to optimize", 곧 모든 시스템이 똑같이 최적화하기 쉬운 것은 아니라는 관점이다. 이 재정의가 곧 residual mapping을 해법으로 내세우는 발판이 된다. 기존의 틀로 설명되지 않는 현상에 고유한 이름과 증거를 붙여 분리해 내야만, 비로소 내 연구 문제로 온전히 세울 수 있다.

단어의 자리 배치 역시 치밀하다. 문장 맨 앞을 여는 부사 "Unexpectedly"는 독자의 통념을 뒤집는 진술이 곧 이어진다는 신호다. 만약 같은 내용을 "Such degradation, surprisingly, is not caused by overfitting"처럼 문장 중간 쉼표 사이에 끼워 넣었다면 놀라움의 힘이 반감되었을 것이다. 더욱이 원문 셋째 단락 앞 문장에는 "(which might be unsurprising)"이라는 괄호가 들어가, 정확도 포화 현상 자체는 놀랍지 않을 수 있다고 미리 선을 그어 둔다. 그 덕분에 문두의 "Unexpectedly"가 정확히 무엇을 겨냥하는지 한층 또렷하게 드러난다.

초록의 구성도 군더더기가 없다. 첫 문장 "Deeper neural networks are more difficult to train"은 문제를 짧게 짚는 출발점이다. 둘째 문장 "We present a residual learning framework to ease the training"에서 큰 틀을 밝힌다. 이어지는 "We explicitly reformulate the layers as learning residual functions"는 구체적인 접근법을 제시하는 대목이다. 그리고 "We provide comprehensive empirical evidence"에서 실험적 입증을 예고한다.

그 뒤에는 구체적인 수치가 촘촘히 뒤따른다. 152 layers, "8× deeper than VGG nets", ImageNet test set 앙상블 오차 3.57%, ILSVRC 2015 분류 1위, CIFAR-10에서의 100층·1000층 분석이 차례로 나온다. "substantially deeper"라는 추상적 형용사를 던진 뒤 빈말로 남기지 않고 숫자로 뒷받침하는 구조다.

---

## 따라 쓰기 — 자기 분야에 적용

기존 연구가 놓친 새로운 병목을 짚어 내고 싶다면 ResNet 서론의 문장 골격을 빌려 쓸 수 있다.

> "Driven by [분야의 기본 가정], a question arises: [그 가정이 정말 성립하는가]? An obstacle to answering this question was [기존에 알려진 장애]. [그 장애가 풀린 뒤], [기존 진단으로 설명되지 않는 현상] has been exposed. Unexpectedly, [그 현상은 기존 원인 때문이 아니다], and [결정적 근거]."

만약 포착한 현상에 아직 통용되는 이름이 없다면 간결한 이름을 붙이고, 왜 기존의 원인으로는 설명되지 않는지 대조 근거를 반드시 나란히 제시해야 한다.

문장의 강조 효과를 살리고 싶을 때는 "Unexpectedly" 같은 태도 부사를 문장 첫머리에 세워 독자의 시선을 새로운 현상에 집중시킬 수 있다. 다만 한 단락에 두 번 이상 쓰면 정작 무엇이 뜻밖의 발견인지 흐려지므로, 가장 핵심적인 문장 한 곳에만 아껴 써야 한다.

마지막으로 초록에서는 문제를 짤막하게 던지고 기여는 반드시 구체적인 수치로 뒷받침해야 한다. ResNet은 층수, 기준 모델 대비 배수, 오차율, 대회 순위를 제시했고, 다른 사례인 ORB-SLAM은 시스템 기능과 27개 평가 sequence를 내세웠다. 이처럼 정해진 지표의 종류나 개수에 얽매일 필요는 없다. 다만 "substantially deeper" 같은 수식어를 썼다면 "152 layers"처럼 그 말을 증명할 수치가 뒤따르는지 확인해야 한다. 수치가 빠진 형용사는 근거 없는 자화자찬으로 읽히기 쉽다.

이처럼 서론에서는 익숙한 질문과 대조 근거로 기존 틀에서 문제를 갈라 세우고, 초록에서는 구체적인 수치로 성과를 증명해야 독자가 연구의 출발점과 기여를 함께 납득한다.

---

## 출처
- `he-2016-resnet` — He, K., Zhang, X., Ren, S., Sun, J., 2016. Deep Residual Learning for Image Recognition. IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 770-778. arXiv:1512.03385.

---
