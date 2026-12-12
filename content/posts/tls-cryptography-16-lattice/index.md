---
title: "TLS/암호 알고리즘 쉽게 이해하기(16) - 격자(Lattice)와 ML-KEM, ML-DSA의 기본 원리"
date: "2026-12-05T08:00:00+09:00"
lastmod: "2026-12-07T15:00:00+09:00"
draft: false
authors: ["YSLee"]
tags: ["Cryptography", "PQC", "Lattice", "LWE", "ML-KEM", "ML-DSA"]
categories: ["Security"]
series: ["TLS/암호 알고리즘 쉽게 이해하기"]
---

[이전 글]({{< ref "posts/tls-cryptography-15-pqc" >}})에서는 양자내성암호 중 키 교환에 사용하는 ML-KEM과 전자서명에 사용하는 ML-DSA를 소개하였다. 두 이름의 ML은 Module-Lattice를 뜻한다.

[RSA]({{< ref "posts/tls-cryptography-8-rsa" >}})는 소인수분해의 어려움을, [ECC]({{< ref "posts/tls-cryptography-11-ecc" >}})는 타원곡선 이산로그 문제의 어려움을 이용하였다. ML-KEM과 ML-DSA는 격자(Lattice)의 점에 작은 오차를 섞으면 원래의 비밀을 찾기 어렵다는 성질을 이용한다.

이번 글에서는 2차원 벡터의 덧셈, 정수 배, 내적과 2×2 행렬 계산으로 이 원리를 알아본다. 작은 숫자로 다음 순서대로 계산해 보기로 한다.

{{< mermaid >}}
flowchart LR
    L["격자<br/>두 벡터로 점 만들기"] --> W["LWE<br/>점에 작은 오차 섞기"]
    W --> K["ML-KEM의 원리<br/>공개키로 비트 보내기"]
    W --> D["ML-DSA의 원리<br/>서명하고 검증하기"]
    K --> N["다음 글<br/>실제 ML-KEM 구현"]
{{< /mermaid >}}

실제 ML-KEM에서 추가로 사용하는 나머지 연산, 다항식, 시드와 OpenSSL 실습은 [다음 글]({{< ref "posts/tls-cryptography-17-ml-kem" >}})에서 다룬다.

이 글에서 사용하는 벡터 계산은 다음과 같다. 행렬 계산은 뒤에서 필요할 때 설명한다.

| 연산 | 계산 방법 | 예 |
| --- | --- | --- |
| 덧셈 | 같은 자리끼리 더한다 | $(3,1)+(-1,3)=(2,4)$ |
| 정수 배 | 각 자리에 같은 정수를 곱한다 | $2\times(-1,3)=(-2,6)$ |
| 내적 | 같은 자리끼리 곱한 후 모두 더한다 | $(3,1)\cdot(2,1)=3\times2+1\times1=7$ |
| 내적의 분배 | 더한 후 내적한 값은 각각 내적하여 더한 값과 같다 | $(\mathbf{a}+\mathbf{b})\cdot\mathbf{r}=\mathbf{a}\cdot\mathbf{r}+\mathbf{b}\cdot\mathbf{r}$ |

## 격자(Lattice)

### 두 벡터로 점 만들기

2차원 평면에서 다음 두 벡터를 정하자. 이 글에서는 벡터를 $\mathbf{b}_1$처럼 굵은 글자로, 숫자를 $s_1$처럼 보통 글자로 쓴다.

- $\mathbf{b}_1=(3,1)$: 오른쪽으로 3, 위로 1
- $\mathbf{b}_2=(-1,3)$: $\mathbf{b}_1$을 반시계 방향으로 90도 돌린 벡터

$\mathbf{b}_1$을 $s_1$번, $\mathbf{b}_2$를 $s_2$번 더하여 점을 만든다. $s_1$과 $s_2$는 정수이며, 음수이면 반대 방향으로 간다. 1.5번처럼 정수가 아닌 횟수는 사용하지 않는다.

{{< math >}}
$$
s_1\mathbf{b}_1+s_2\mathbf{b}_2
$$
{{< /math >}}

예를 들어 $(s_1,s_2)=(1,2)$이면 $(3,1)+2\times(-1,3)=(1,7)$이다.

{{< figure src="lattice-basis.svg" alt="b1=(3,1)과 b2=(-1,3)을 정수 배하여 더해서 만든 점들. b1을 한 번, b2를 두 번 더하면 (1,7)에 도달한다." caption="두 기저 벡터를 정수 배하여 더해서 만든 점들" >}}

| 정수 쌍 $(s_1,s_2)$ | 계산 | 도달한 점 |
| --- | --- | --- |
| $(1,0)$ | $\mathbf{b}_1$ | $(3,1)$ |
| $(0,1)$ | $\mathbf{b}_2$ | $(-1,3)$ |
| $(1,1)$ | $\mathbf{b}_1+\mathbf{b}_2$ | $(2,4)$ |
| $(1,2)$ | $\mathbf{b}_1+2\mathbf{b}_2$ | $(1,7)$ |
| $(-1,1)$ | $-\mathbf{b}_1+\mathbf{b}_2$ | $(-4,2)$ |

모든 정수 쌍에 대해 이렇게 만든 점을 모으면 그림처럼 일정한 간격으로 반복되는 점들이 생긴다.

**격자(Lattice)는 기저 벡터들을 정수 배하여 더해서 만들 수 있는 모든 점의 집합이다.** 이때 사용한 $\mathbf{b}_1$, $\mathbf{b}_2$를 기저 벡터(basis vector)라고 한다.

$\mathbf{b}_2$가 $\mathbf{b}_1$을 90도 돌린 벡터라는 관계는 다음 글에서 다항식을 설명할 때 다시 사용한다.

### 행렬로 줄여 쓰기

두 기저 벡터를 세로로 세워 나란히 놓은 것을 행렬 $\mathbf{A}$라 하고, 정수 쌍을 벡터 $\mathbf{s}=(s_1,s_2)$로 묶자. 그러면 점을 만드는 계산을 $\mathbf{A}\mathbf{s}$로 줄여 쓸 수 있다.

{{< math >}}
$$
\begin{aligned}
\mathbf{A}\mathbf{s}&=\begin{pmatrix}3&-1\\1&3\end{pmatrix}\begin{pmatrix}s_1\\s_2\end{pmatrix}=s_1\begin{pmatrix}3\\1\end{pmatrix}+s_2\begin{pmatrix}-1\\3\end{pmatrix}=s_1\mathbf{b}_1+s_2\mathbf{b}_2 &&\quad \text{행렬과 벡터의 곱}\\[6pt]
\mathbf{A}\mathbf{s}&=\begin{pmatrix}3&-1\\1&3\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=1\begin{pmatrix}3\\1\end{pmatrix}+2\begin{pmatrix}-1\\3\end{pmatrix}=\begin{pmatrix}1\\7\end{pmatrix} &&\quad \mathbf{s}=(1,2)\text{인 경우}
\end{aligned}
$$
{{< /math >}}

이 글에서는 글꼴로 행렬, 벡터, 숫자를 구분한다.

| 종류 | 표기 | 이 글의 예 |
| --- | --- | --- |
| 행렬 | 굵은 대문자 | $\mathbf{A}$ |
| 벡터 | 굵은 소문자 | $\mathbf{b}_1$, $\mathbf{s}$, $\mathbf{e}$, $\mathbf{t}$, $\mathbf{r}$, $\mathbf{u}$ |
| 숫자 | 기울인 보통 글자 | $s_1$, $s_2$, $v$, $m$, $c$ |

굵은 글자는 아래 첨자가 붙어도 벡터이다. $\mathbf{b}_1$은 첫째 기저 벡터이고, $s_1$은 벡터 $\mathbf{s}$의 첫째 숫자이다.

실제 ML-KEM-768은 숫자 768개로 이루어진 기저 벡터 768개를 묶은 큰 행렬 $\mathbf{A}$를 사용한다.

### 격자점에서 정수 쌍 되찾기

Alice가 비밀로 정수 쌍 $\mathbf{s}=(1,2)$를 정하고, 그 격자점 $\mathbf{p}=\mathbf{A}\mathbf{s}=(1,7)$을 공개하였다고 하자. 행렬 $\mathbf{A}$도 공개되어 있다. 다른 사람이 $\mathbf{s}$를 알아낼 수 있을까?

$\mathbf{A}$를 곱한 계산은 역행렬 $\mathbf{A}^{-1}$을 곱하여 되돌릴 수 있다. 2×2 행렬의 역행렬은 다음 공식으로 구하며, $ad-bc$가 0이 아니면 항상 존재한다. 기저 벡터가 수직인지와는 관계가 없다.

{{< math >}}
$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}
$$
{{< /math >}}

공개된 $\mathbf{A}$와 $\mathbf{p}$만으로 다음과 같이 $\mathbf{s}$를 구할 수 있다.

{{< math >}}
$$
\begin{aligned}
\mathbf{A}^{-1}&=\frac{1}{3\times3-(-1)\times1}\begin{pmatrix}3&1\\-1&3\end{pmatrix} &&\quad \text{역행렬 공식}\\[6pt]
&=\frac{1}{10}\begin{pmatrix}3&1\\-1&3\end{pmatrix}\\[6pt]
\mathbf{s}&=\mathbf{A}^{-1}\mathbf{p} &&\quad \text{양변에 }\mathbf{A}^{-1}\\[6pt]
&=\frac{1}{10}\begin{pmatrix}3\times1+1\times7\\-1\times1+3\times7\end{pmatrix} &&\quad \mathbf{p}=(1,7)\text{ 대입}\\[6pt]
&=\frac{1}{10}\begin{pmatrix}10\\20\end{pmatrix}=\begin{pmatrix}1\\2\end{pmatrix}
\end{aligned}
$$
{{< /math >}}

비밀 $(1,2)$가 바로 나온다. 격자점을 그대로 공개하면 비밀이 드러나는 것이다.

## 오차를 섞은 공개값: LWE

### 격자점에 작은 오차 더하기

이번에는 Alice가 격자점 $\mathbf{p}=(1,7)$을 그대로 공개하지 않고, 작은 오차 $\mathbf{e}=(1,-1)$을 더한 점을 공개한다.

{{< math >}}
$$
\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}=(1,7)+(1,-1)=(2,6)
$$
{{< /math >}}

오차의 각 숫자는 $-1$, $0$, $+1$ 중에서 고른다. 이 규칙은 공개되어 있지만 실제로 고른 값은 Alice만 안다.

{{< figure src="lwe-public-point.svg" alt="격자점 (1,7)에 오차 (1,-1)을 더한 공개점 (2,6). (2,6) 주변의 점선 사각형 안에는 격자점이 (1,7) 하나뿐이다." caption="공개점은 격자점에서 오차만큼 벗어난 점이다" >}}

| 값 | 이 예의 값 | 아는 사람 |
| --- | --- | --- |
| 기저 벡터 $\mathbf{b}_1$, $\mathbf{b}_2$ (행렬 $\mathbf{A}$) | $(3,1)$, $(-1,3)$ | 모두 |
| 오차의 범위 | 각 숫자가 $-1$, $0$, $+1$ 중 하나 | 모두 |
| 비밀 $\mathbf{s}$ | $(1,2)$ | Alice |
| 격자점 $\mathbf{p}=\mathbf{A}\mathbf{s}$ | $(1,7)$ | Alice |
| 오차 $\mathbf{e}$ | $(1,-1)$ | Alice |
| 공개값 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$ | $(2,6)$ | 모두 |

### 두 값에 함께 섞이는 오차

공개 정보만 가진 Chuck이 앞에서와 같이 $\mathbf{t}$에 $\mathbf{A}^{-1}$을 곱해 보자.

{{< math >}}
$$
\begin{aligned}
\mathbf{A}^{-1}\mathbf{t}&=\mathbf{A}^{-1}(\mathbf{A}\mathbf{s}+\mathbf{e}) &&\quad \mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}\\[6pt]
&=\mathbf{s}+\mathbf{A}^{-1}\mathbf{e} &&\quad \text{비밀}+\text{오차에서 온 부분}\\[6pt]
&=\begin{pmatrix}1\\2\end{pmatrix}+\frac{1}{10}\begin{pmatrix}3\times1+1\times(-1)\\-1\times1+3\times(-1)\end{pmatrix} &&\quad \mathbf{s}\text{와 }\mathbf{e}\text{는 Alice만 안다}\\[6pt]
&=\begin{pmatrix}1\\2\end{pmatrix}+\begin{pmatrix}0.2\\-0.4\end{pmatrix}=\begin{pmatrix}1.2\\1.6\end{pmatrix} &&\quad \text{Chuck이 얻는 값}
\end{aligned}
$$
{{< /math >}}

Chuck이 실제로 계산할 수 있는 값은 마지막의 $(1.2,1.6)$뿐이다. 오차 $(1,-1)$은 $\mathbf{A}^{-1}$을 거치면서 $(0.2,-0.4)$가 되어 두 값 모두에 섞여 들어간다. Chuck은 $\mathbf{e}$를 모르므로 어느 부분이 오차에서 왔는지 알 수 없고, 섞인 오차를 직접 빼낼 수 없다.

### 오차를 추측하여 풀기

Chuck이 할 수 있는 가장 직접적인 방법은 가능한 오차를 모두 넣어 보는 것이다. 오차 후보 $\mathbf{x}$를 $\mathbf{t}$에서 빼고 $\mathbf{A}^{-1}$을 곱했을 때 두 값이 모두 정수이면, 빼고 남은 점이 격자점이라는 뜻이다.

| 오차 후보 $\mathbf{x}$ | $\mathbf{t}-\mathbf{x}$ | $\mathbf{A}^{-1}(\mathbf{t}-\mathbf{x})$ | 둘 다 정수인가? |
| --- | --- | --- | :---: |
| $(-1,-1)$ | $(3,7)$ | $(1.6,\ 1.8)$ | |
| $(-1,0)$ | $(3,6)$ | $(1.5,\ 1.5)$ | |
| $(-1,1)$ | $(3,5)$ | $(1.4,\ 1.2)$ | |
| $(0,-1)$ | $(2,7)$ | $(1.3,\ 1.9)$ | |
| $(0,0)$ | $(2,6)$ | $(1.2,\ 1.6)$ | |
| $(0,1)$ | $(2,5)$ | $(1.1,\ 1.3)$ | |
| $(1,-1)$ | $(1,7)$ | $(1,\ 2)$ | O |
| $(1,0)$ | $(1,6)$ | $(0.9,\ 1.7)$ | |
| $(1,1)$ | $(1,5)$ | $(0.8,\ 1.4)$ | |

9가지 중 하나만 정수가 되므로 Chuck은 비밀 $(1,2)$를 찾는다. 앞의 그림에서 점선 사각형 안에 격자점이 $(1,7)$ 하나뿐인 것과 같은 결과이다. 답은 하나로 정해져 있고, 2차원에서는 9번만 시도하면 그 답을 찾을 수 있다.

그런데 넣어 보아야 할 조합의 수는 차원이 늘어날수록 빠르게 커진다.

| 비밀과 오차의 차원 | 오차 숫자 하나의 경우 수 | 넣어 볼 조합의 수 |
| --- | ---: | ---: |
| 2 (이 글의 예) | 3 | $3^2=9$ |
| 10 | 3 | $3^{10}=59{,}049$ |
| 768 (ML-KEM-768) | 5 ($-2$부터 $+2$) | $5^{768}$, 약 $10^{537}$ |

이 수는 모든 조합을 넣어 보는 방법의 계산량이다. 이보다 효율적인 공격 방법들도 연구되어 있으므로, 실제 알고리즘의 파라미터는 알려진 공격 방법들을 모두 고려하여 정한다. 중요한 것은 정보가 부족해서 답을 정할 수 없는 것이 아니라, 답은 정해져 있지만 큰 차원에서 그 답을 찾는 계산이 너무 많다는 점이다.

오차가 없다면 768차원의 연립방정식도 역행렬이나 소거법으로 컴퓨터가 금방 풀 수 있다. 따라서 차원이 크다는 것만으로는 안전하지 않으며, 안전성은 오차가 섞인 식에서 비밀을 찾는 계산이 현실적인 시간 안에 끝나지 않는다는 데서 나온다.

앞의 1.2와 1.6을 반올림하기만 해도 $(1,2)$가 나온다는 것을 눈치챘을 수도 있다. 이 작은 예에서는 오차에서 온 부분 $\mathbf{A}^{-1}\mathbf{e}=(0.2,-0.4)$의 각 숫자의 절댓값이 0.5보다 작기 때문이다. 다음 글에서 볼 것처럼 나머지 연산을 사용하면 이런 반올림이 통하지 않는다.

지금까지의 내용을 한 문장으로 정리하면 다음과 같다.

**LWE(Learning With Errors)는 공개된 행렬 $\mathbf{A}$와, $\mathbf{A}\mathbf{s}$에 작은 오차 $\mathbf{e}$를 더한 $\mathbf{t}$만 보고 비밀 $\mathbf{s}$를 찾는 문제이다.** 실제 암호에 사용하는 LWE에는 나머지 연산이 더해지며, 이것은 다음 글에서 완성한다.

## ML-KEM의 기본 원리: 공개키로 비트 보내기

ML-KEM의 목적은 Alice와 Bob이 공개된 통신만으로 같은 비밀 값을 나누어 갖는 것이다. 여기서는 그 핵심인 "Alice의 공개키를 이용하여 Bob이 비트 하나를 Alice에게 보내는 방법"을 알아본다. 실제 ML-KEM은 같은 방법으로 256비트를 보내고, 그 값으로 공유 비밀을 만든다.

이 절의 2차원 예는 계산이 어떻게 맞아떨어지는지 보기 위한 것이며, 안전한 암호는 아니다. 앞에서 본 것처럼 이 크기에서는 오차 후보를 모두 넣어 보면 비밀을 쉽게 찾을 수 있다.

### 1단계: Alice의 키 생성과 공개

Alice는 앞에서 만든 값을 그대로 키로 사용한다.

| 구분 | 값 | 공개 여부 |
| --- | --- | --- |
| 개인키 | $\mathbf{s}=(1,2)$ | 비공개 |
| 공개키 | $\mathbf{A}$ ($\mathbf{b}_1=(3,1)$, $\mathbf{b}_2=(-1,3)$), $\mathbf{t}=(2,6)$ | 공개 |

비밀 $\mathbf{s}$의 각 숫자도 $-2$부터 $+2$ 사이의 작은 정수에서 고른다. 그 이유는 뒤에서 알아본다. 오차 $\mathbf{e}$는 공개키를 만든 후에는 보관할 필요가 없다.

### 2단계: Bob의 비트 전송

Bob은 보낼 비트 $m$(0 또는 1)을 정하고, 자신만 아는 값 세 개를 고른다.

| Bob이 고르는 값 | 이 예의 값 | 고르는 범위 |
| --- | --- | --- |
| 비밀 $\mathbf{r}$ | $(2,1)$ | 각 숫자가 $-2$부터 $+2$ |
| $\mathbf{u}$에 더할 오차 벡터 $\mathbf{e}_1$ | $(1,0)$ | 각 숫자가 $-1$, $0$, $+1$ 중 하나 |
| $v$에 더할 오차 숫자 $e_2$ | $-1$ | $-1$, $0$, $+1$ 중 하나 |

그리고 Alice의 공개키로 다음 두 값을 계산하여 Alice에게 보낸다.

{{< math >}}
$$
\begin{aligned}
\mathbf{u}&=(\mathbf{b}_1\cdot\mathbf{r},\ \mathbf{b}_2\cdot\mathbf{r})+\mathbf{e}_1 &&\quad \text{내적}+\text{오차}\\[6pt]
&=(3\times2+1\times1,\ -1\times2+3\times1)+(1,0)=(8,1)\\[6pt]
v&=\mathbf{t}\cdot\mathbf{r}+e_2+20m &&\quad \text{내적}+\text{오차}+\text{비트}\\[6pt]
&=(2\times2+6\times1)-1+20m=9+20m
\end{aligned}
$$
{{< /math >}}

$v$의 $20m$은 비트를 표시한 부분이다. 비트가 0이면 0을, 1이면 20을 더한다. 20은 뒤에서 볼 작은 오차보다 충분히 큰 값으로 정한 것이다. 오차 $\mathbf{e}_1$, $e_2$를 더하는 이유도 뒤에서 알아본다.

### 3단계: Alice의 비트 복원

Alice는 받은 $\mathbf{u}$와 자신의 비밀 $\mathbf{s}$로 $\mathbf{s}\cdot\mathbf{u}=1\times8+2\times1=10$을 계산하여 $v$에서 빼고, 결과가 0과 20 중 어느 쪽에 가까운지로 비트를 읽는다.

| | 비트 $m=0$ | 비트 $m=1$ |
| --- | ---: | ---: |
| Bob이 보낸 $v$ | 9 | 29 |
| Alice가 계산한 $\mathbf{s}\cdot\mathbf{u}$ | 10 | 10 |
| $v-\mathbf{s}\cdot\mathbf{u}$ | $-1$ | 19 |
| 0과 20 중 가까운 값 | 0 | 20 |
| Alice가 읽은 비트 | 0 | 1 |

{{< figure src="kem-decode.svg" alt="-10부터 30까지의 수직선. 0에 가까운 값은 비트 0, 20에 가까운 값은 비트 1로 읽는다. 예제의 결과 -1과 19가 표시되어 있다." caption="Alice는 0과 20 중 어느 쪽에 가까운지로 비트를 읽는다" >}}

### 계산이 맞아떨어지는 이유

Alice는 Bob의 $\mathbf{r}$을 모르는데도 비트를 바르게 읽었다. Alice와 Bob이 계산한 값을 풀어 쓰면 그 이유를 알 수 있다.

{{< math >}}
$$
\begin{aligned}
\mathbf{s}\cdot\mathbf{u}&=s_1(\mathbf{b}_1\cdot\mathbf{r})+s_2(\mathbf{b}_2\cdot\mathbf{r})+\mathbf{s}\cdot\mathbf{e}_1 &&\quad \mathbf{u}\text{ 대입}\\[6pt]
&=(s_1\mathbf{b}_1+s_2\mathbf{b}_2)\cdot\mathbf{r}+\mathbf{s}\cdot\mathbf{e}_1 &&\quad \text{내적의 분배}\\[6pt]
&=\mathbf{p}\cdot\mathbf{r}+\mathbf{s}\cdot\mathbf{e}_1\\[6pt]
v&=(\mathbf{p}+\mathbf{e})\cdot\mathbf{r}+e_2+20m &&\quad \mathbf{t}=\mathbf{p}+\mathbf{e}\text{ 대입}\\[6pt]
&=\mathbf{p}\cdot\mathbf{r}+\mathbf{e}\cdot\mathbf{r}+e_2+20m\\[6pt]
v-\mathbf{s}\cdot\mathbf{u}&=20m+\mathbf{e}\cdot\mathbf{r}+e_2-\mathbf{s}\cdot\mathbf{e}_1 &&\quad \mathbf{p}\cdot\mathbf{r}\text{ 소거}
\end{aligned}
$$
{{< /math >}}

Alice가 계산한 $\mathbf{s}\cdot\mathbf{u}$와 Bob이 계산한 $v$에는 같은 값 $\mathbf{p}\cdot\mathbf{r}$이 들어 있다. Alice는 $\mathbf{r}$을, Bob은 $\mathbf{s}$를 모르지만 두 값에 같은 $\mathbf{p}\cdot\mathbf{r}$이 들어 있으므로 빼면 지워진다. 남는 것은 비트 $20m$과 작은 오차 세 항이다.

| 남는 오차의 항 | 무엇이 곱해졌나 | 이 예의 값 |
| --- | --- | ---: |
| $\mathbf{e}\cdot\mathbf{r}$ | Alice의 오차와 Bob의 비밀 | $1\times2+(-1)\times1=1$ |
| $e_2$ | Bob이 $v$에 더한 오차 | $-1$ |
| $-\mathbf{s}\cdot\mathbf{e}_1$ | Alice의 비밀과 Bob의 오차 | $-(1\times1+2\times0)=-1$ |
| 합 | | $-1$ |

### Bob도 오차를 더하는 이유

$\mathbf{e}_1$이 없다면 $\mathbf{u}=(\mathbf{b}_1\cdot\mathbf{r},\ \mathbf{b}_2\cdot\mathbf{r})=(7,1)$이다. 이 값은 $\mathbf{A}$의 행과 열을 바꾼 행렬 $\mathbf{A}^{\mathsf T}$에 $\mathbf{r}$을 곱한 것과 같다. $\mathbf{A}^{\mathsf T}$의 각 행이 기저 벡터이기 때문이다. 그러면 Chuck은 앞에서 $\mathbf{s}$를 구한 것처럼 역행렬로 $\mathbf{r}$을 구하고, 비트까지 읽을 수 있다.

{{< math >}}
$$
\begin{aligned}
\mathbf{u}&=\mathbf{A}^{\mathsf T}\mathbf{r}=\begin{pmatrix}3&1\\-1&3\end{pmatrix}\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}\mathbf{b}_1\cdot\mathbf{r}\\\mathbf{b}_2\cdot\mathbf{r}\end{pmatrix}=\begin{pmatrix}7\\1\end{pmatrix} &&\quad \mathbf{e}_1\text{이 없는 경우}\\[6pt]
\mathbf{r}&=(\mathbf{A}^{\mathsf T})^{-1}\mathbf{u}=\frac{1}{10}\begin{pmatrix}3&-1\\1&3\end{pmatrix}\begin{pmatrix}7\\1\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix} &&\quad \text{Chuck이 역행렬로 계산}\\[6pt]
v-\mathbf{t}\cdot\mathbf{r}&=(9+20m)-10=20m-1 &&\quad \text{Chuck도 비트를 읽는다}
\end{aligned}
$$
{{< /math >}}

$\mathbf{e}_1$을 더한 $\mathbf{u}=(8,1)$은 Alice의 공개값 $\mathbf{t}$와 같은 형태, 즉 격자 계산에 작은 오차를 더한 값이다. Chuck이 $\mathbf{u}$에서 $\mathbf{r}$을 찾으려면 $\mathbf{t}$에서 $\mathbf{s}$를 찾을 때와 같은 형태의 오차가 섞인 식을 풀어야 한다. 다만 이 작은 예에서는 $(\mathbf{A}^{\mathsf T})^{-1}\mathbf{u}=(2.3,1.1)$을 반올림하면 $\mathbf{r}=(2,1)$이 나온다. 앞에서 $(1.2,1.6)$을 반올림하여 $\mathbf{s}$를 구한 것과 같은 이유이며, 다음 글에서 볼 것처럼 나머지 연산을 사용하면 이런 반올림이 통하지 않는다.

$v$에 더하는 $e_2$도 같은 이유로 필요하다. $v$도 $\mathbf{r}$에 관한 식이므로, 오차 없이 보내면 Chuck에게 $\mathbf{r}$과 비트 $m$에 관한 오차 없는 식 하나를 더 알려 주게 된다.

### 비밀도 작은 수여야 하는 이유

남는 오차에는 비밀과 오차를 곱한 항이 들어 있다. 이 예의 규칙대로 $\mathbf{s}$와 $\mathbf{r}$의 각 숫자는 $-2$부터 $+2$, $\mathbf{e}$, $\mathbf{e}_1$, $e_2$의 각 숫자는 $-1$부터 $+1$에서 고르면, 남는 오차의 크기는 다음을 넘지 않는다.

{{< math >}}
$$
\begin{aligned}
|\mathbf{e}\cdot\mathbf{r}|&\le1\times2+1\times2=4 &&\quad \text{각 숫자의 최댓값}\\[6pt]
|e_2|&\le1\\[6pt]
|\mathbf{s}\cdot\mathbf{e}_1|&\le2\times1+2\times1=4\\[6pt]
|\mathbf{e}\cdot\mathbf{r}+e_2-\mathbf{s}\cdot\mathbf{e}_1|&\le4+1+4=9 &&\quad \text{판정 경계 10보다 작다}
\end{aligned}
$$
{{< /math >}}

남는 오차가 10에 닿지 않으므로 이 예에서 Alice는 항상 비트를 바르게 읽는다.

비밀이 큰 수였다면 남는 오차도 커져서 Alice도 비트를 잘못 읽을 수 있다. 그래서 ML-KEM은 오차뿐 아니라 비밀도 작은 수에서 고른다.

### 전체 과정

Bob이 비트 1을 보내는 과정을 정리하면 다음과 같다.

{{< mermaid >}}
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A: 개인키 s=(1,2), 오차 e=(1,-1)<br/>t = As + e = (2,6)
    A->>B: 1단계 공개키 b1=(3,1), b2=(-1,3), t=(2,6)
    Note over B: 비밀 r=(2,1), 오차 e1=(1,0), e2=-1<br/>보낼 비트 m=1
    Note over B: u = (b1·r, b2·r) + e1 = (8,1)<br/>v = t·r + e2 + 20m = 29
    B->>A: 2단계 u=(8,1), v=29
    Note over A: 3단계 s·u = 10<br/>v - s·u = 19, 20에 가까우므로 m=1
{{< /mermaid >}}

통신을 엿보는 Chuck은 화살표로 오간 값을 모두 볼 수 있다.

| Chuck이 본 값 | 들어 있는 식 |
| --- | --- |
| $\mathbf{A}$, $\mathbf{t}$ | Alice의 비밀 $\mathbf{s}$에 오차 $\mathbf{e}$가 섞인 식 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$ |
| $\mathbf{u}$, $v$ | Bob의 비밀 $\mathbf{r}$에 오차 $\mathbf{e}_1$, $e_2$가 섞인 식 |

Chuck이 볼 수 있는 값은 모두 비밀에 오차가 섞인 식이다. 실제 ML-KEM은 이와 같은 형태의 식을 큰 차원에서 만들고, 그런 식에서 비밀을 찾기 어렵다는 Module-LWE 문제의 어려움을 이용한다. Module-LWE는 다음 글에서 설명한다.

### 행렬 표기와의 대응

표준 문서는 같은 계산을 행렬로 표기한다. 앞에서 본 것처럼 $\mathbf{A}^{\mathsf T}\mathbf{r}$은 각 기저 벡터와 $\mathbf{r}$의 내적을 차례로 늘어놓은 것이고, 두 벡터의 내적 $\mathbf{t}\cdot\mathbf{r}$은 행렬 곱 $\mathbf{t}^{\mathsf T}\mathbf{r}$로 쓴다.

| 이 글의 표현 | 행렬 표기 |
| --- | --- |
| $\mathbf{p}=s_1\mathbf{b}_1+s_2\mathbf{b}_2$ | $\mathbf{A}\mathbf{s}$ |
| $\mathbf{t}=\mathbf{p}+\mathbf{e}$ | $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$ |
| $\mathbf{u}=(\mathbf{b}_1\cdot\mathbf{r},\ \mathbf{b}_2\cdot\mathbf{r})+\mathbf{e}_1$ | $\mathbf{u}=\mathbf{A}^{\mathsf T}\mathbf{r}+\mathbf{e}_1$ |
| $v=\mathbf{t}\cdot\mathbf{r}+e_2+20m$ | $v=\mathbf{t}^{\mathsf T}\mathbf{r}+e_2+\mu$ |
| $v-\mathbf{s}\cdot\mathbf{u}$ | $v-\mathbf{s}^{\mathsf T}\mathbf{u}$ |

[FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)에서는 Bob의 비밀 $\mathbf{r}$을 $\mathbf{y}$로, 비트를 표시한 값 $20m$에 해당하는 것을 $\mu$로 표기한다.

## ML-DSA의 기본 원리: 같은 형태의 키로 서명하기

[전자서명]({{< ref "posts/tls-cryptography-9-dsa" >}})에서는 Alice가 개인키로 메시지에 서명하고, Bob은 Alice의 공개키로 그 서명이 Alice가 만든 것인지 확인한다. ML-DSA의 공개키도 앞과 같은 형태이다. 표준을 따라 비밀을 $\mathbf{s}_1$, 오차를 $\mathbf{s}_2$로 부르며, 여기서는 앞의 숫자를 그대로 사용하여 $\mathbf{s}_1=(1,2)$, $\mathbf{s}_2=(1,-1)$, $\mathbf{t}=\mathbf{A}\mathbf{s}_1+\mathbf{s}_2=(2,6)$으로 둔다. 굵은 글자이므로 앞에서 본 숫자 $s_1$, $s_2$가 아니라 벡터이다. 실제로는 ML-KEM과 ML-DSA의 키를 각각 따로 만든다.

서명의 목표는 $\mathbf{s}_1$을 보여 주지 않으면서 $\mathbf{s}_1$을 알고 있다는 것을 메시지와 묶어서 보여 주는 것이다.

### Alice의 서명

| 단계 | Alice의 계산 | 이 예의 값 |
| --- | --- | --- |
| 1 | 임의의 정수 쌍 $\mathbf{y}$를 고른다 | $\mathbf{y}=(4,1)$ |
| 2 | 격자점 $\mathbf{w}=\mathbf{A}\mathbf{y}$를 계산한다 | $\mathbf{w}=4\mathbf{b}_1+1\mathbf{b}_2=(11,7)$ |
| 3 | $\mathbf{w}$의 각 숫자를 10 단위로 반올림한 대략값을 만든다 | $(10,10)$ |
| 4 | 메시지와 대략값을 해시하여 작은 수 $c$를 정한다 | $c=2$ |
| 5 | $\mathbf{z}=\mathbf{y}+c\mathbf{s}_1$을 계산한다 | $(4,1)+2\times(1,2)=(6,5)$ |

서명은 $(c,\mathbf{z})=(2,(6,5))$이다. $c$는 해시 결과로 정해지므로 Alice가 마음대로 고를 수 없다. 이 예에서는 해시 결과가 2가 나왔다고 가정한다.

### Bob의 검증

Bob은 $\mathbf{s}_1$을 모르지만 공개키 $\mathbf{t}$와 서명 $(c,\mathbf{z})$로 다음을 계산한다.

{{< math >}}
$$
\mathbf{A}\mathbf{z}-c\mathbf{t}=(6\mathbf{b}_1+5\mathbf{b}_2)-2\times(2,6)=(13,21)-(4,12)=(9,9)
$$
{{< /math >}}

이 값이 Alice의 $\mathbf{w}=(11,7)$과 가까운 이유는 식을 풀어 쓰면 알 수 있다.

{{< math >}}
$$
\begin{aligned}
\mathbf{A}\mathbf{z}&=\mathbf{A}(\mathbf{y}+c\mathbf{s}_1)=\mathbf{A}\mathbf{y}+c\mathbf{A}\mathbf{s}_1 &&\quad \mathbf{z}=\mathbf{y}+c\mathbf{s}_1\\[6pt]
c\mathbf{t}&=c(\mathbf{A}\mathbf{s}_1+\mathbf{s}_2)=c\mathbf{A}\mathbf{s}_1+c\mathbf{s}_2 &&\quad \mathbf{t}=\mathbf{A}\mathbf{s}_1+\mathbf{s}_2\\[6pt]
\mathbf{A}\mathbf{z}-c\mathbf{t}&=\mathbf{A}\mathbf{y}-c\mathbf{s}_2=\mathbf{w}-c\mathbf{s}_2 &&\quad c\mathbf{A}\mathbf{s}_1\text{이 지워진다}\\[6pt]
&=(11,7)-2\times(1,-1)=(9,9) &&\quad \text{이 예의 값}
\end{aligned}
$$
{{< /math >}}

ML-KEM에서 $v-\mathbf{s}\cdot\mathbf{u}$를 계산하면 $\mathbf{p}\cdot\mathbf{r}$이 지워진 것과 같은 원리이다. 남은 차이 $-c\mathbf{s}_2$는 작은 오차이므로, Bob이 $(9,9)$를 10 단위로 반올림하면 Alice와 같은 대략값 $(10,10)$을 얻는다.

{{< figure src="dsa-rounding.svg" alt="10 단위 격자 칸. w=(11,7)과 Az-ct=(9,9)가 모두 (10,10)으로 반올림되는 같은 칸 안에 있다." caption="w와 Az-ct는 조금 다르지만 같은 대략값으로 반올림된다" >}}

Bob은 메시지와 대략값 $(10,10)$을 해시하여 서명에 들어 있는 $c=2$가 나오는지 확인한다. 같은 값이 나오면 서명을 받아들인다. 메시지가 바뀌면 해시 결과가 달라지므로 $c$가 맞지 않게 된다. 이 예의 $c$는 설명을 위한 작은 수라서 우연히 같은 값이 나올 수도 있지만, 실제 ML-DSA는 긴 해시 출력을 비교하므로 그럴 가능성을 무시할 수 있다.

{{< mermaid >}}
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A: 개인키 s1=(1,2), s2=(1,-1)<br/>공개키 t = As1 + s2 = (2,6)
    Note over A: y=(4,1), w = Ay = (11,7)<br/>대략값 (10,10), c = H(메시지, (10,10)) = 2<br/>z = y + c·s1 = (6,5)
    A->>B: 메시지, 서명 (c=2, z=(6,5))
    Note over B: Az - c·t = (9,9), 대략값 (10,10)<br/>H(메시지, (10,10)) = 2 = c 이므로 서명 확인
{{< /mermaid >}}

### 실제 ML-DSA에서 더하는 조건

이 작은 예는 원리만 보여 주며, 실제 ML-DSA의 세부 연산은 이와 다르다. 실제 ML-DSA에는 다음과 같은 조건이 더해진다.

- 공개키에는 $\mathbf{t}$ 전체가 아니라 $\mathbf{t}$의 상위 부분만 넣어 크기를 줄인다. 그 대신 서명에 Bob이 대략값을 정확히 다시 만들 수 있도록 돕는 보정 정보(hint)를 함께 넣는다.
- $\mathbf{z}=\mathbf{y}+c\mathbf{s}_1$에는 $\mathbf{s}_1$이 들어 있다. $\mathbf{z}$가 $\mathbf{s}_1$에 관한 정보를 드러내지 않도록, $\mathbf{z}$의 숫자가 정해진 범위를 벗어나면 $\mathbf{y}$를 버리고 처음부터 다시 계산한다.
- $\mathbf{w}$가 반올림의 경계(이 예에서는 5, 15 등)에 너무 가까우면 Bob의 대략값이 달라질 수 있다. 이런 경우에도 다시 계산한다.
- 2차원에서는 Bob의 계산을 거꾸로 하여 $\mathbf{s}_1$ 없이도 맞는 $\mathbf{z}$를 만들어 낼 수 있다. 실제 ML-DSA는 $\mathbf{z}$의 각 숫자가 정해진 크기보다 작아야 서명으로 인정한다. 큰 차원과 나머지 연산에서는 $\mathbf{s}_1$ 없이 이런 $\mathbf{z}$를 찾기 어렵다. ML-DSA의 안전성은 Module-LWE와 함께, 이와 관련된 다른 격자 문제(Module-SIS 계열)의 어려움에 기반한다.

ML-KEM과 ML-DSA를 비교하면 다음과 같다.

| | ML-KEM | ML-DSA |
| --- | --- | --- |
| 공개키 | $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$ | $\mathbf{t}=\mathbf{A}\mathbf{s}_1+\mathbf{s}_2$ |
| 비밀이 지워지는 계산 | $v-\mathbf{s}\cdot\mathbf{u}$에서 $\mathbf{p}\cdot\mathbf{r}$이 지워진다 | $\mathbf{A}\mathbf{z}-c\mathbf{t}$에서 $c\mathbf{A}\mathbf{s}_1$이 지워진다 |
| 남는 오차를 다루는 방법 | 0과 20 중 가까운 쪽으로 읽는다 | 10 단위 대략값으로 비교한다 |

ML-DSA의 실제 동작은 [19편]({{< ref "posts/tls-cryptography-19-ml-dsa" >}})에서 OpenSSL로 확인한다.

## 2차원 예와 실제 알고리즘의 차이

이 글의 2차원 예는 원리를 보기 위한 것이며, 실제 ML-KEM-768은 다음과 같이 다르다.

| 항목 | 이 글의 예 | ML-KEM-768 |
| --- | --- | --- |
| 비밀과 오차의 차원 | 2 | 768 |
| 계산 결과의 범위 | 정수 그대로 | 3329로 나눈 나머지 |
| 공개 행렬 $\mathbf{A}$ | 숫자를 그대로 공개 | 32바이트 시드로 만들어 냄 |
| 한 번에 보내는 비트 | 1 | 256 |
| 비밀과 오차의 범위 | $-2$부터 $+2$, $-1$부터 $+1$ | $-2$부터 $+2$ |

768차원 행렬을 그대로 사용하면 숫자가 $768\times768=589{,}824$개 필요하다. ML-KEM은 이 행렬을 다항식으로 구성하여 적은 숫자로 같은 계산을 한다. 이 구조가 이름에 들어 있는 Module-Lattice이다.

**Module-Lattice는 행렬의 칸에 정수 대신 다항식을 넣어 만든 격자로, 다항식 하나가 큰 행렬 블록 하나를 대신한다.** 자세한 내용은 다음 글에서 알아본다.

RSA와 ECC가 기반하는 소인수분해와 이산로그 문제는 충분히 큰 양자컴퓨터가 있으면 쇼어 알고리즘으로 효율적으로 풀 수 있다. 오차가 섞인 격자 문제에 대해서는 이런 효율적인 양자 알고리즘이 알려져 있지 않다. ML-KEM과 ML-DSA는 현재 알려진 일반 컴퓨터와 양자컴퓨터의 공격 방법을 고려하여 차원과 오차 등의 파라미터를 정하였다. 양자컴퓨터로 절대 풀 수 없다는 것이 증명되었다는 의미는 아니다.

## 정리

이 글에서 알아본 내용을 한 문장씩 정리하면 다음과 같다.

| 용어 | 한 문장 설명 |
| --- | --- |
| 격자(Lattice) | 기저 벡터들을 정수 배하여 더해서 만들 수 있는 모든 점의 집합 |
| LWE | 공개된 $\mathbf{A}$와, $\mathbf{A}\mathbf{s}$에 작은 오차 $\mathbf{e}$를 더한 $\mathbf{t}$만 보고 비밀 $\mathbf{s}$를 찾는 문제 |
| ML-KEM의 원리 | Bob이 공개키를 섞어 비트를 보내면, Alice는 비밀 $\mathbf{s}$로 $\mathbf{s}\cdot\mathbf{u}$를 빼서 비밀 부분을 지우고 남은 값으로 비트를 읽는다 |
| ML-DSA의 원리 | Alice가 $\mathbf{z}=\mathbf{y}+c\mathbf{s}_1$을 보내면, Bob은 $\mathbf{A}\mathbf{z}-c\mathbf{t}$로 $\mathbf{w}$의 대략값을 다시 만들어 해시가 맞는지 확인한다 |
| Module-Lattice | 행렬의 칸에 정수 대신 다항식을 넣어 만든 격자 (다음 글) |

{{< mermaid >}}
flowchart TD
    K["공개키의 형태<br/>t = As + e<br/>(키는 알고리즘마다 따로 생성)"] --> E["ML-KEM<br/>u = Aᵀr + e1, v = t·r + e2 + 20m"]
    E --> E2["Alice: v - s·u<br/>= 20m + 작은 오차"]
    K --> S["ML-DSA<br/>z = y + c·s1"]
    S --> S2["Bob: Az - c·t<br/>= w - c·s2 ≈ w"]
{{< /mermaid >}}

두 알고리즘 모두 대응하는 항을 빼서 비밀 부분을 지우고 작은 오차만 남기는 계산을 이용한다. ML-KEM에서는 개인키를 가진 Alice가 이 계산으로 비트를 읽고, ML-DSA에서는 공개키만 가진 Bob이 이 계산으로 서명을 확인한다. 실제 알고리즘은 이런 형태의 오차가 섞인 식과 관련된 모듈 격자 문제의 계산상 어려움을 이용한다.

다음 글에서는 이 원리에 나머지 연산, 다항식, 시드를 더하여 실제 ML-KEM이 어떻게 구성되는지 알아보고, OpenSSL로 실제 동작을 확인해 보기로 한다.
