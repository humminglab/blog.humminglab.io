---
title: "TLS/암호 알고리즘 쉽게 이해하기(17) - ML-KEM의 실제 구성과 OpenSSL 실습"
date: "2026-12-06T08:00:00+09:00"
lastmod: "2026-12-07T15:00:00+09:00"
draft: false
authors: ["YSLee"]
tags: ["Cryptography", "PQC", "ML-KEM", "Module-LWE", "OpenSSL"]
categories: ["Security"]
series: ["TLS/암호 알고리즘 쉽게 이해하기"]
---

[이전 글]({{< ref "posts/tls-cryptography-16-lattice" >}})에서는 2차원 벡터로 ML-KEM의 기본 원리를 알아보았다. Alice는 공개키 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$를 공개하고, Bob은 $\mathbf{u}=\mathbf{A}^{\mathsf T}\mathbf{r}+\mathbf{e}_1$과 $v=\mathbf{t}\cdot\mathbf{r}+e_2+20m$을 보낸다. Alice는 $v-\mathbf{s}\cdot\mathbf{u}$를 계산하여 비밀 부분을 지우고, 남은 값이 0과 20 중 어느 쪽에 가까운지로 비트를 읽는다.

이 원리를 실제 암호로 사용하려면 몇 가지를 더해야 한다. 이번 글에서는 실제 ML-KEM-768이 16편의 원리에 무엇을 더하였는지 알아보고, OpenSSL로 실제 동작을 확인한다. 기호는 16편과 같이 행렬은 굵은 대문자($\mathbf{A}$), 벡터는 굵은 소문자($\mathbf{s}$), 숫자는 기울인 보통 글자($v$)로 쓴다.

| 16편의 2차원 예 | 실제 ML-KEM-768 | 더한 이유 |
| --- | --- | --- |
| 정수를 그대로 계산 | 3329로 나눈 나머지로 계산 | 계산값을 12비트 범위로 고정하고, 오차가 섞인 나머지 연산 식을 만든다 |
| 2차원 벡터, 2×2 행렬 | 계수 256개의 다항식 3개, 3×3 다항식 행렬 | 768차원을 적은 숫자로 표현하고 빠르게 계산한다 |
| 행렬 $\mathbf{A}$를 그대로 공개 | 32바이트 시드로 $\mathbf{A}$를 생성 | 공개키 크기를 줄인다 |
| 비트 1개 전송 | 256비트 난수를 캡슐로 보내고 32바이트 공유 비밀 생성 | 대칭키 암호에 사용할 공유 비밀을 만든다 |
| $\mathbf{u}$, $v$를 그대로 전송 | 계수를 10비트, 4비트로 압축 | 캡슐 크기를 줄인다 |

이 글은 표의 순서대로 진행한다.

{{< mermaid >}}
flowchart LR
    M["나머지 연산<br/>mod 3329"] --> P["다항식<br/>Module-Lattice"]
    P --> S["시드<br/>A, s, e 생성"]
    S --> K["KEM 절차<br/>주고받는 데이터"]
    K --> O["OpenSSL 실습"]
{{< /mermaid >}}

## 나머지 연산(mod q)을 더하는 이유

### 숫자를 원 위에 놓기

16편의 계산을 768차원으로 늘리고 곱셈을 반복하면 숫자가 계속 커진다. ML-KEM은 모든 계산 결과를 $q=3329$로 나눈 나머지로 바꾼다. 결과는 항상 0부터 3328 사이에 있으므로 숫자 하나를 12비트($2^{12}=4096$)로 저장할 수 있다.

나머지 연산을 하면 수들은 직선이 아니라 원 위에 놓인다. 3328 다음은 0이고, $-1$은 3328과 같다. 16편의 예에 작은 $q=41$을 적용하여 확인해 보자. 비트 1을 표시하는 값 20은 41의 절반 정도이다. 실제 ML-KEM도 3329의 절반 정도인 1665를 사용한다.

16편 예의 값 $\mathbf{t}=(2,6)$, $\mathbf{u}=(8,1)$, $v=29$(비트 1) 또는 $9$(비트 0)는 모두 0부터 40 사이에 있으므로 나머지 연산을 해도 그대로이다. Alice의 계산 결과는 다음과 같다.

| | 비트 0 | 비트 1 |
| --- | ---: | ---: |
| $v-\mathbf{s}\cdot\mathbf{u}$ | $9-10=-1$ | $29-10=19$ |
| 41로 나눈 나머지 | 40 | 19 |
| 원 위에서 가까운 기준값 | 0 (한 칸 차이) | 20 (한 칸 차이) |
| Alice가 읽은 비트 | 0 | 1 |

{{< figure src="mod-circle.svg" alt="0부터 40까지를 원 위에 배치한 그림. 40은 0의 바로 옆에 있어 비트 0으로, 19는 20의 바로 옆에 있어 비트 1로 읽는다." caption="mod 41에서는 40이 0의 바로 옆에 있다" >}}

40은 직선에서는 0과 멀지만 원 위에서는 0의 바로 옆이다. Alice는 결과가 원 위에서 0에 가까운지, 20에 가까운지로 비트를 읽는다.

### 반올림이 통하지 않는 이유

16편에서 Chuck은 공개값에 역행렬을 곱하여 $\mathbf{A}^{-1}\mathbf{t}=\mathbf{s}+\mathbf{A}^{-1}\mathbf{e}=(1.2,1.6)$을 얻었다. 오차에서 온 부분 $\mathbf{A}^{-1}\mathbf{e}=(0.2,-0.4)$가 작아서 반올림만 해도 비밀 $(1,2)$가 나왔다.

나머지 연산은 정수만 다루므로 역행렬 공식의 $\frac{1}{10}$ 대신 10과 곱하면 1이 되는 수를 곱한다. 41은 1과 자기 자신으로만 나누어지는 수(소수)이므로, mod 41에서는 0이 아닌 수마다 이런 수가 항상 있다. $10\times37=370=9\times41+1$이므로 mod 41에서는 37을 곱하는 것이 10으로 나누는 것과 같다. 따라서 mod 41에서 역행렬은 다음과 같다.

{{< math >}}
$$
\mathbf{A}^{-1}=\frac{1}{10}\begin{pmatrix}3&1\\-1&3\end{pmatrix}\;\longrightarrow\;37\begin{pmatrix}3&1\\-1&3\end{pmatrix}\bmod 41
$$
{{< /math >}}

16편과 같은 계산을 mod 41에서 해 보자. 아래에서 $\equiv$는 41로 나눈 나머지가 같다는 뜻이다.

{{< math >}}
$$
\begin{aligned}
\mathbf{A}^{-1}\mathbf{t}&=\mathbf{s}+\mathbf{A}^{-1}\mathbf{e} &&\quad \text{16편과 같은 식}\\[6pt]
\mathbf{A}^{-1}\mathbf{e}&=37\begin{pmatrix}3\times1+1\times(-1)\\-1\times1+3\times(-1)\end{pmatrix}=\begin{pmatrix}74\\-148\end{pmatrix}\equiv\begin{pmatrix}33\\16\end{pmatrix} &&\quad \text{16편에서는 }(0.2,-0.4)\\[6pt]
\mathbf{A}^{-1}\mathbf{t}&\equiv\begin{pmatrix}1\\2\end{pmatrix}+\begin{pmatrix}33\\16\end{pmatrix}=\begin{pmatrix}34\\18\end{pmatrix} &&\quad \text{Chuck이 얻는 값}
\end{aligned}
$$
{{< /math >}}

정수 계산에서 0.2였던 오차 부분이 33이 되었다. 작은 오차에 37을 곱하고 41로 나눈 나머지를 취하면 더 이상 작은 값으로 남지 않기 때문이다. Chuck이 얻은 $(34,18)$은 비밀 $(1,2)$와 관계가 없어 보이는 값이며, 16편처럼 소수점 아래를 반올림하여 비밀을 구할 수 없다. 역행렬은 나머지 연산에서도 쉽게 구할 수 있지만, 섞여 들어간 $\mathbf{A}^{-1}\mathbf{e}$가 큰 값이 되어 반올림으로는 떼어 낼 수 없다. 실제 ML-KEM의 $\mathbf{A}$는 이 예처럼 수직인 기저가 아니라 무작위로 만든 행렬이며, 나머지 연산과 작은 오차, 큰 차원을 함께 사용한다.

오차가 없다면 $\mathbf{A}^{-1}\mathbf{t}$가 정확히 $(1,2)$가 된다. 나머지 연산만으로는 부족하고 오차가 반드시 있어야 하는 이유이다.

### 오차를 추측하는 방법과 작은 비밀

Chuck이 16편처럼 오차 후보 9개를 모두 넣어 보면 어떨까? 정수 계산에서는 결과가 정수인지로 정답을 골랐다. 나머지 연산에서는 $\mathbf{A}^{-1}$을 곱하면 언제나 0부터 40 사이의 정수가 나오므로 이 기준을 사용할 수 없다. 대신 결과가 비밀의 범위($-2$부터 $+2$) 안에 있는지를 본다. 아래 표에서는 21부터 40까지의 값을 41을 뺀 음수로 바꾸어 표시하였다. 예를 들어 34는 $-7$이다.

| 오차 후보 $\mathbf{x}$ | $\mathbf{t}-\mathbf{x}$ | $\mathbf{A}^{-1}(\mathbf{t}-\mathbf{x})$ | 비밀의 범위 안인가? |
| --- | --- | --- | :---: |
| $(-1,-1)$ | $(3,7)$ | $(18,10)$ | |
| $(-1,0)$ | $(3,6)$ | $(-19,-19)$ | |
| $(-1,1)$ | $(3,5)$ | $(-15,-7)$ | |
| $(0,-1)$ | $(2,7)$ | $(-11,6)$ | |
| $(0,0)$ | $(2,6)$ | $(-7,18)$ | |
| $(0,1)$ | $(2,5)$ | $(-3,-11)$ | |
| $(1,-1)$ | $(1,7)$ | $(1,2)$ | O |
| $(1,0)$ | $(1,6)$ | $(5,14)$ | |
| $(1,1)$ | $(1,5)$ | $(9,-15)$ | |

이 예에서도 정답은 하나뿐이지만, 정답을 구별하는 기준은 비밀이 작은 수라는 조건이다. 16편에서 비밀이 작아야 했던 이유는 Alice가 비트를 바르게 읽기 위해서였다. 나머지 연산을 사용하면 비밀이 작다는 것이 정답을 정하는 조건도 된다. 768차원에서 이렇게 모든 후보를 넣어 보는 계산량은 16편에서 본 것처럼 감당할 수 없을 만큼 크다. 실제 LWE의 안전성은 이처럼 정답을 찾는 계산이 어렵다는 데 있다.

이제 16편의 LWE 정의에 나머지 연산을 더하여 완성할 수 있다.

**LWE(Learning With Errors)는 공개된 행렬 $\mathbf{A}$와 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e} \bmod q$만 보고 비밀 $\mathbf{s}$를 찾는 문제이다.** ML-KEM에서는 비밀 $\mathbf{s}$도 작은 수에서 고른다.

### q = 3329

ML-KEM은 $q=3329$를 사용한다. 3329는 소수이고 12비트에 들어간다. 또한 $3328=256\times13$이므로, 뒤에서 설명할 다항식 곱셈을 빠르게 하는 방법(NTT)을 사용할 수 있다.

## 다항식으로 큰 행렬 줄이기

### 16편의 기저를 다항식으로 쓰기

16편에서 $\mathbf{b}_2=(-1,3)$은 $\mathbf{b}_1=(3,1)$을 90도 돌린 벡터였다. 이 관계를 다항식으로 표현해 보자. 여기서 $X$는 값을 대입하는 변수가 아니라 계수의 자리를 구분하는 기호이다. 벡터 $(a_0,a_1)$을 다항식 $a_0+a_1X$로 쓰고 $X^2=-1$이라는 규칙을 정하면, 90도 회전은 $X$를 곱하는 것과 같다.

{{< math >}}
$$
\begin{aligned}
X\cdot(3+X)&=3X+X^2 &&\quad \mathbf{b}_1=(3,1)\text{을 다항식으로 쓴 것에 }X\text{를 곱한다}\\[6pt]
&=-1+3X &&\quad X^2=-1\\[6pt]
&\rightarrow(-1,3)=\mathbf{b}_2 &&\quad \text{계수를 벡터로 다시 읽는다}
\end{aligned}
$$
{{< /math >}}

그러면 격자점 $\mathbf{A}\mathbf{s}=s_1\mathbf{b}_1+s_2\mathbf{b}_2$를 다항식 곱셈 하나로 쓸 수 있다.

{{< math >}}
$$
\begin{aligned}
s_1\mathbf{b}_1+s_2\mathbf{b}_2&\rightarrow s_1(3+X)+s_2X(3+X) &&\quad \mathbf{b}_2\text{는 }\mathbf{b}_1\text{에 }X\text{를 곱한 것}\\[6pt]
&=(s_1+s_2X)(3+X) &&\quad \text{공통인 }(3+X)\text{로 묶는다}
\end{aligned}
$$
{{< /math >}}

$\mathbf{s}=(1,2)$를 넣어 보면 16편의 격자점 $\mathbf{p}=(1,7)$이 나온다.

{{< math >}}
$$
\begin{aligned}
(1+2X)(3+X)&=3+X+6X+2X^2=3+7X+2X^2 &&\quad \text{전개}\\[6pt]
&=3+7X-2=1+7X &&\quad X^2=-1\\[6pt]
&\rightarrow(1,7)=\mathbf{p} &&\quad \text{16편의 격자점}
\end{aligned}
$$
{{< /math >}}

숫자 4개로 이루어진 행렬 $\mathbf{A}$를 다항식 $3+X$의 숫자 2개로 표현한 것이다.

이 격자의 점에 $X$를 곱한 점, 즉 90도 돌린 점도 같은 격자의 점이다. $X$를 곱하면 $\mathbf{b}_1$은 $\mathbf{b}_2$가 되고 $\mathbf{b}_2$는 $-\mathbf{b}_1$이 되기 때문이다. 다항식 곱셈으로 만든 격자는 이처럼 다항식을 곱해도 격자 안에 머무는 구조를 갖는다.

$X^2=-1$은 다항식을 $X^2+1$로 나눈 나머지만 남긴다는 규칙과 같다. ML-KEM은 숫자에 대한 나머지 연산(mod 3329)과 함께 다항식에 대한 나머지 연산도 사용한다.

### 4차원으로 늘려 보기

$X^4=-1$로 정하면 계수 4개의 다항식을 사용할 수 있다. $X$를 곱하면 계수가 한 칸씩 옆으로 이동하고, 맨 끝의 계수는 부호가 바뀌어 맨 앞으로 온다.

{{< figure src="poly-shift.svg" alt="계수 (1,2,3,4)에 X를 곱하면 (-4,1,2,3)이 된다. 각 계수가 한 칸씩 이동하고 마지막 계수는 부호가 바뀌어 맨 앞으로 온다." caption="X를 곱하면 계수가 한 칸씩 이동한다" >}}

다항식 $a=1+2X+3X^2+4X^3$에 $s=s_0+s_1X+s_2X^2+s_3X^3$을 곱하는 것은 $a$, $Xa$, $X^2a$, $X^3a$를 열로 갖는 행렬에 계수 벡터 $(s_0,s_1,s_2,s_3)$를 곱하는 것과 같다. 다항식의 계수는 상수항부터 0번으로 번호를 매긴다.

{{< math >}}
$$
a\cdot s=s_0a+s_1Xa+s_2X^2a+s_3X^3a=
\begin{pmatrix}1&-4&-3&-2\\2&1&-4&-3\\3&2&1&-4\\4&3&2&1\end{pmatrix}
\begin{pmatrix}s_0\\s_1\\s_2\\s_3\end{pmatrix}
$$
{{< /math >}}

숫자 16개로 이루어진 4×4 행렬이 다항식의 계수 4개로 정해진다. 16편의 2차원 예는 이 규칙에서 계수가 2개인 경우이다.

### ML-KEM-768의 행렬

ML-KEM은 계수 256개의 다항식과 $X^{256}=-1$ 규칙을 사용한다. 다항식 하나가 256×256 행렬 블록 하나에 해당한다. ML-KEM-768은 다항식 3개를 묶어 벡터를 만들고, 다항식 9개로 이루어진 3×3 다항식 행렬을 사용한다.

이제부터는 다항식 하나를 숫자 하나처럼 다룬다. 기호도 FIPS 203과 같이 다항식 하나는 보통 글자로, 다항식을 묶은 벡터와 행렬은 굵은 글자로 쓴다.

| 종류 | 표기 | 이 글의 예 |
| --- | --- | --- |
| 숫자, 다항식 하나 | 기울인 보통 글자 | $q$, $v$, $e_2$, $\mu$ |
| 다항식 3개의 벡터 | 굵은 소문자 | $\mathbf{s}$, $\mathbf{e}$, $\mathbf{t}$, $\mathbf{y}$, $\mathbf{e}_1$, $\mathbf{u}$ |
| 3×3 다항식 행렬 | 굵은 대문자 | $\mathbf{A}$, $\hat{\mathbf{A}}$ |

{{< figure src="ml-kem-768-layout.svg" alt="768×768 행렬을 256×256 블록 9개로 나눈 그림과, 같은 계산을 다항식 3×3 행렬로 표현한 그림" caption="ML-KEM-768의 행렬: 256×256 블록 9개가 각각 다항식 하나로 정해진다" >}}

| | 정수 행렬로 펼친 경우 | 다항식으로 표현한 경우 |
| --- | ---: | ---: |
| 행렬 $\mathbf{A}$ | $768\times768=589{,}824$개 | 다항식 9개, $9\times256=2{,}304$개 |
| 비밀 $\mathbf{s}$, 오차 $\mathbf{e}$, 공개값 $\mathbf{t}$ | 각각 768개 | 각각 다항식 3개, $3\times256=768$개 |

16편에서 정의한 Module-Lattice가 이 구조이다.

**Module-Lattice는 행렬의 칸에 정수 대신 다항식을 넣어 만든 격자로, 다항식 하나가 256×256 행렬 블록 하나를 대신한다.**

이 격자 위에서 정의한 LWE를 Module-LWE라고 한다.

**Module-LWE는 다항식 행렬 $\mathbf{A}$와 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$만 보고 계수가 작은 다항식 벡터 $\mathbf{s}$를 찾는 문제이다.** 계수는 mod 3329, 다항식은 mod $X^{256}+1$로 계산한다. ML-KEM은 이 문제의 어려움을 기반으로 한다. ML-DSA는 이와 함께 관련된 다른 모듈 격자 문제(Module-SIS 계열)도 이용한다.

이름이 비슷하지만 Module과 모듈러 연산은 다른 개념이다.

| 용어 | 뜻 | ML-KEM에서 |
| --- | --- | --- |
| Module | 다항식을 원소로 갖는 벡터와 행렬의 구조 | 다항식 3개의 벡터, 3×3 다항식 행렬 |
| 모듈러 연산(mod) | 나눈 나머지만 남기는 계산 | 계수는 mod 3329, 다항식은 mod $X^{256}+1$ |

### NTT: 빠른 다항식 곱셈

계수 256개의 다항식 두 개를 그대로 곱하면 계수끼리의 곱셈이 $256\times256=65{,}536$번 필요하다. ML-KEM은 NTT(Number Theoretic Transform)라는 변환을 사용한다. FFT와 비슷한 방법으로 두 다항식을 변환하면, 다항식 곱셈이 계수 2개씩 짝지은 128개의 짧은 곱셈으로 바뀌어 계산량이 크게 줄어든다.

이 변환에는 256번 곱해야 처음으로 1이 되는 수가 필요하다. mod 3329에서는 17이 이 조건을 만족한다($17^{128}\equiv-1$, $17^{256}\equiv1$). FIPS 203은 행렬 $\mathbf{A}$를 처음부터 NTT로 변환된 형태 $\hat{\mathbf{A}}$로 만들고, 공개키의 $\mathbf{t}$와 개인키의 $\mathbf{s}$도 변환된 형태 $\hat{\mathbf{t}}$, $\hat{\mathbf{s}}$로 저장한다. 이 글의 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$ 같은 식은 이해를 위해 변환 전의 형태로 쓴다.

## 짧은 시드로 행렬과 비밀 만들기

### 시드로 보내는 공개 행렬

ML-KEM-768의 $\hat{\mathbf{A}}$를 그대로 보낼 때의 크기는 다음과 같다.

{{< math >}}
$$
2{,}304\text{개}\times12\text{비트}\div8=3{,}456\text{바이트}\qquad \text{계수 수}\times\text{계수당 비트}
$$
{{< /math >}}

공개키에는 행렬 대신 32바이트 시드 $\rho$를 넣는다. 양쪽은 시드 $\rho$에 각 칸의 위치를 나타내는 두 바이트(열 번호, 행 번호)를 붙여 SHAKE128에 넣고, 칸마다 다른 출력을 얻어 같은 $\hat{\mathbf{A}}$를 만든다. SHAKE128은 입력에 따라 원하는 길이의 출력을 만드는 해시 함수이며, 그 출력에서 12비트씩 읽어 3329보다 작은 값만 계수로 사용한다.

### 작은 수로 만드는 비밀과 오차

비밀 $\mathbf{s}$와 오차 $\mathbf{e}$는 다른 시드 $\sigma$에서 만든다. $\sigma$에 다항식마다 다른 번호를 붙여 SHAKE256에 넣으므로, 시드 하나에서 서로 다른 다항식 6개를 얻는다. ML-KEM-768에서는 SHAKE256의 출력에서 4비트 $b_0$, $b_1$, $b_2$, $b_3$를 읽어 계수 하나를 만든다.

{{< math >}}
$$
\begin{aligned}
x&=(b_0+b_1)-(b_2+b_3) &&\quad b_i\text{는 0 또는 1}\\[6pt]
&\in\{-2,-1,0,+1,+2\} &&\quad \text{예: 비트 }1,1,0,0\text{이면 }2,\ 1,0,0,1\text{이면 }0
\end{aligned}
$$
{{< /math >}}

이 방법을 CBD(Centered Binomial Distribution)라고 하며, 각 값이 나올 확률은 다음과 같다.

| 값 | $-2$ | $-1$ | $0$ | $+1$ | $+2$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| 확률 | 1/16 | 4/16 | 6/16 | 4/16 | 1/16 |

0 근처의 작은 값이 자주 나온다. 16편에서 비밀과 오차를 작은 수에서 고른 것을 실제로는 이렇게 한다.

### 키 생성 과정

키 생성에 사용하는 난수는 32바이트 $d$와 $z$ 두 개뿐이다. $d$ 뒤에 다항식 벡터의 길이 $k$(ML-KEM-768에서는 3)를 1바이트로 붙여 SHA3-512 해시 함수 $G$에 넣고, 64바이트 결과를 32바이트씩 나누어 $\rho$와 $\sigma$로 사용한다. 식으로는 $(\rho,\sigma)=G(d \Vert k)$로 쓰며, $\Vert$는 바이트열을 이어 붙인다는 뜻이다. 나머지 값은 모두 이 두 시드에서 계산한다. $z$는 키 생성 계산에 사용하지 않고 개인키에 그대로 보관하며, 뒤에서 설명할 역캡슐화 실패 처리에 사용한다.

{{< mermaid >}}
flowchart LR
    D["d ‖ k<br/>32바이트 난수, 1바이트"] --> G["G = SHA3-512"]
    G --> R["ρ (32바이트)"]
    G --> S["σ (32바이트)"]
    R --> A["Â: 3×3 다항식 행렬<br/>SHAKE128로 생성"]
    S --> SE["s, e: 다항식 3개씩<br/>계수 -2 ~ +2 (CBD)"]
    A --> T["t = As + e"]
    SE --> T
    T --> EK["공개키 ek<br/>NTT(t) ‖ ρ"]
    R --> EK
    Z["z<br/>32바이트 난수"] --> DK["개인키 dk에 보관"]
{{< /mermaid >}}

이 글의 실습에서 사용한 OpenSSL 3.5는 기본 설정에서 개인키 파일에 $d$와 $z$를 합친 64바이트를 seed로 함께 저장한다. 이 64바이트만 있으면 같은 키 쌍을 다시 만들 수 있으므로 seed도 개인키와 같이 보호해야 한다.

## 실제로 주고받는 데이터와 절차

### 키 생성: 공개키와 개인키

FIPS 203에서는 공개키를 캡슐화 키(encapsulation key, $ek$), 개인키를 역캡슐화 키(decapsulation key, $dk$)라고 부른다.

| 데이터 | 구성 | ML-KEM-768 크기 |
| --- | --- | ---: |
| 공개키 $ek$ | $\hat{\mathbf{t}}$ (다항식 3개, 계수당 12비트) $\Vert$ $\rho$ | $1{,}152+32=1{,}184$바이트 |
| 개인키 $dk$ | $\hat{\mathbf{s}}$ (계수당 12비트) $\Vert$ $ek$ $\Vert$ $H(ek)$ $\Vert$ $z$ | $1{,}152+1{,}184+32+32=2{,}400$바이트 |

$\hat{\mathbf{t}}$와 $\hat{\mathbf{s}}$는 NTT로 변환된 형태의 $\mathbf{t}$와 $\mathbf{s}$이며, 계수를 12비트씩 바이트열로 인코딩하여 이어 붙인다. $H$는 SHA3-256이다. 개인키에 공개키와 그 해시가 함께 들어 있는 것은 역캡슐화에서 Bob과 같은 계산을 다시 하는 데 필요하기 때문이다.

### 캡슐화: Bob

16편에서 Bob은 비트 하나를 보냈다. 실제 ML-KEM에서 Bob은 32바이트(256비트) 난수 $m$을 만들고, $m$을 암호화한 캡슐만 보낸다. $m$의 비트는 다항식 $v$의 계수 256개에 하나씩 표시한다.

1. 32바이트 난수 $m$을 만든다.
2. $(K, r)=G(m \Vert H(ek))$를 계산한다. 앞의 32바이트 $K$가 공유 비밀이고, 뒤의 32바이트 $r$은 암호화에 사용할 시드이다.
3. $\rho$로 $\hat{\mathbf{A}}$를 다시 만들고, $r$에 다항식마다 다른 번호를 붙여 작은 계수의 $\mathbf{y}$, $\mathbf{e}_1$, $e_2$를 만든다.
4. $\mathbf{u}=\mathbf{A}^{\mathsf T}\mathbf{y}+\mathbf{e}_1$, $v=\mathbf{t}^{\mathsf T}\mathbf{y}+e_2+\mu$를 계산한다. $\mu$는 $m$의 비트가 0이면 0, 1이면 1665를 계수로 갖는 다항식이다.
5. $\mathbf{u}$와 $v$를 압축하여 캡슐 $c$를 만든다.

4단계의 $\mathbf{A}^{\mathsf T}$는 3×3 다항식 행렬의 행과 열을 바꾼 것이며, 각 칸에 들어 있는 다항식의 계수 순서는 바꾸지 않는다. $\mathbf{t}^{\mathsf T}\mathbf{y}$는 $\mathbf{t}$와 $\mathbf{y}$에서 같은 자리의 다항식끼리 곱하여 더한 다항식 하나이다. 16편의 내적과 같은 계산을 숫자 대신 다항식으로 하는 것이다.

16편의 예와 비교하면 다음과 같다.

| 16편의 예 | ML-KEM-768 |
| --- | --- |
| Bob의 비밀 $\mathbf{r}=(2,1)$ | $\mathbf{y}$: 다항식 3개, 계수 $-2$부터 $+2$ |
| 오차 $\mathbf{e}_1$, $e_2$ | $\mathbf{e}_1$: 다항식 3개, $e_2$: 다항식 1개 |
| 비트 $m$ 하나, $20m$ | 256비트 $m$, 계수가 0 또는 1665인 $\mu$ |
| $\mathbf{u}$, $v$ | $\mathbf{u}$: 다항식 3개, $v$: 다항식 1개 |
| 0과 20 중 가까운 값 | 각 계수마다 0과 1665 중 가까운 값 |

FIPS 203은 Bob의 비밀 벡터를 $\mathbf{r}$ 대신 $\mathbf{y}$로 표기하고, 보통 글자 $r$은 $\mathbf{y}$를 만드는 32바이트 시드를 가리킨다.

### 압축

$\mathbf{u}$와 $v$의 계수는 0부터 3328 사이의 12비트 값이다. ML-KEM-768은 $\mathbf{u}$의 계수를 10비트로, $v$의 계수를 4비트로 반올림하여 보낸다. Alice가 압축을 풀어 0부터 3328 사이의 값으로 되돌리면 원래 값과 조금 차이가 난다. 차이는 앞에서 본 원 위의 거리로 재며, 최대 차이는 한 단계 크기의 절반을 정수로 반올림한 값이다.

| | 압축 비트 수 | 단계 수 | 한 단계 크기 | 최대 차이 |
| --- | ---: | ---: | ---: | ---: |
| $\mathbf{u}$의 계수 | 10 | $2^{10}=1{,}024$ | $3329/1024\approx3.25$ | 2 |
| $v$의 계수 | 4 | $2^4=16$ | $3329/16\approx208$ | 104 |

Alice는 결과가 0과 1665 중 어디에 가까운지만 보면 되므로, 기준값에서 경계까지 약 832($\approx q/4$)만큼의 여유가 있다. 압축으로 생긴 차이는 Bob이 더한 오차와 같은 역할을 한다. $\mathbf{u}$의 차이는 Alice가 $\mathbf{s}$와 곱하는 계산을 거쳐 최종 결과에 더해진다. 모든 오차를 더한 값이 이 여유를 넘지 않을 확률이 매우 높도록 파라미터를 정하였기 때문에 $v$는 계수당 4비트만 보내도 된다.

어느 한 계수에서라도 남은 오차가 이 여유를 넘으면 그 비트를 잘못 읽어 Alice가 다른 $m$을 복원하게 된다. FIPS 203은 정상적으로 만든 캡슐에서 ML-KEM-768의 두 공유 비밀이 서로 달라질 확률을 $2^{-164.8}$로 추정한다([FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) Table 1).

### 역캡슐화: Alice

1. 받은 캡슐을 $\mathbf{u}$와 $v$로 나누어 압축을 풀고, $w=v-\mathbf{s}^{\mathsf T}\mathbf{u}$를 계산한다. 각 계수가 0과 1665 중 어디에 가까운지로 $m^{\prime}$을 복원한다.
2. $(K^{\prime}, r^{\prime})=G(m^{\prime} \Vert H(ek))$를 계산한다.
3. $m^{\prime}$과 $r^{\prime}$으로 Bob과 같은 암호화를 다시 하여 캡슐 $c^{\prime}$을 만든다.
4. $c^{\prime}$이 받은 캡슐 $c$와 같으면 $K^{\prime}$을 공유 비밀로 사용한다. 다르면 $z$와 $c$로 만든 다른 값 $J(z \Vert c)$를 반환한다. $J$는 SHAKE256으로 32바이트를 만드는 함수이다.

3과 4단계는 조작된 캡슐에 대한 Alice의 반응으로 개인키 정보가 새어 나가는 것을 막기 위한 것이다. 공격자가 일부러 오차를 조절한 캡슐을 보내고 Alice의 반응을 관찰하면 개인키 $\mathbf{s}$에 관한 정보를 얻을 수 있다. Bob이 사용한 $\mathbf{y}$, $\mathbf{e}_1$, $e_2$는 모두 $m$과 $ek$에서 정해지므로, Alice는 복원한 $m^{\prime}$으로 같은 캡슐을 다시 만들어 받은 캡슐과 비교할 수 있다. 정상적으로 만든 캡슐에서 $m$을 바르게 복원했다면 같은 캡슐이 나온다.

비교 결과가 다르면 Alice는 실패를 따로 알리지 않고 $J(z \Vert c)$로 만든 32바이트 값을 반환한다. 이것을 implicit rejection이라고 한다. 반환값만으로는 비교의 성공 여부가 드러나지 않으며, 이 경우 Alice와 상대방의 공유 비밀이 서로 달라진다. 캡슐 길이 같은 형식 검사는 이와 별도로 하며, 이 비교가 상대방이 누구인지 인증해 주는 것은 아니다.

### 전체 절차

{{< mermaid >}}
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A: KeyGen<br/>G(d ‖ k) → ρ, σ → Â, s, e<br/>t = As + e, z는 dk에 보관
    A->>B: 공개키 ek = NTT(t) ‖ ρ (1,184바이트)
    Note over B: Encaps<br/>m: 32바이트 난수<br/>(K, r) = G(m ‖ H(ek))<br/>u = Aᵀy + e1, v = tᵀy + e2 + μ<br/>u, v를 압축하여 캡슐 c
    B->>A: 캡슐 c (1,088바이트)
    Note over A: Decaps<br/>w = v - sᵀu 에서 m' 복원<br/>(K', r') = G(m' ‖ H(ek))<br/>다시 암호화하여 c와 비교
    Note over A,B: 정상 수행 시 같은 공유 비밀 K (32바이트)<br/>K 자체는 전송하지 않음
{{< /mermaid >}}

캡슐을 만드는 과정을 캡슐화(Encapsulation), 개인키로 캡슐에서 공유 비밀을 구하는 과정을 역캡슐화(Decapsulation)라고 한다. 캡슐 안에는 공유 비밀 $K$가 직접 들어 있지 않고, 같은 $K$를 계산할 수 있는 $m$을 암호화한 값이 들어 있다. 이것이 KEM(Key Encapsulation Mechanism)이다.

| 값 | 만드는 쪽 | 상대에게 보내는가? |
| --- | --- | --- |
| 공개키 $ek$ | Alice | Bob에게 보낸다 |
| 개인키 $dk$ | Alice | 보내지 않는다 |
| 캡슐 $c$ | Bob | Alice에게 보낸다 |
| 공유 비밀 $K$ | Alice와 Bob이 각각 계산 | 보내지 않는다 |

[ECDH]({{< ref "posts/tls-cryptography-12-ecc2" >}})에서는 Alice와 Bob이 각자 키 쌍을 만들어 서로 공개키를 보냈다. ML-KEM에서는 한쪽이 공개키를 보내고 다른 쪽이 캡슐을 돌려주는 것으로 같은 목적을 달성한다.

ML-KEM 내부의 암호화 부분(FIPS 203의 K-PKE)은 ML-KEM 안에서만 사용하도록 정의된 것이며, 범용 공개키 암호로 따로 사용하지 않는다. ML-KEM은 상대방이 누구인지 확인하는 인증 기능을 제공하지 않으므로, TLS에서는 인증서와 서명으로 인증을 별도로 처리한다.

### 파라미터와 데이터 크기

FIPS 203은 다항식 벡터의 길이 $k$에 따라 세 가지 파라미터를 정의한다.

| 파라미터 | $k$ | 보안 범주 | 비밀 계수 범위 | 압축 비트 ($\mathbf{u}$, $v$) | 공개키 | 개인키 | 캡슐 | 공유 비밀 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ML-KEM-512 | 2 | 1 | $-3$부터 $+3$ | 10, 4 | 800 B | 1,632 B | 768 B | 32 B |
| ML-KEM-768 | 3 | 3 | $-2$부터 $+2$ | 10, 4 | 1,184 B | 2,400 B | 1,088 B | 32 B |
| ML-KEM-1024 | 4 | 5 | $-2$부터 $+2$ | 11, 5 | 1,568 B | 3,168 B | 1,568 B | 32 B |

이름의 512, 768, 1024는 $k\times256$, 즉 비밀 벡터를 정수로 펼쳤을 때의 차원이다. RSA의 키 길이와는 다른 의미의 숫자이다. 보안 범주 1, 3, 5는 NIST가 AES-128, AES-192, AES-256의 키를 찾는 데 드는 계산량을 기준으로 정한 범주이며, 각 파라미터의 범주는 알려진 공격 방법에 근거한 평가이다. ML-KEM-512의 비밀 계수 범위는 $\mathbf{y}$와 $\mathbf{s}$, $\mathbf{e}$에 적용되며, $\mathbf{e}_1$, $e_2$는 세 파라미터 모두 $-2$부터 $+2$이다.

ML-KEM-768의 크기는 다음과 같이 계산된다.

| 데이터 | 계산 | 크기 |
| --- | --- | ---: |
| 공개키 | $\hat{\mathbf{t}}$: $3\times256\times12\div8=1{,}152$, $\rho$: 32 | 1,184 B |
| 캡슐 | $\mathbf{u}$: $3\times256\times10\div8=960$, $v$: $256\times4\div8=128$ | 1,088 B |
| 개인키 | $\hat{\mathbf{s}}$: 1,152, $ek$: 1,184, $H(ek)$: 32, $z$: 32 | 2,400 B |

TLS에서 전송량을 볼 때는 32바이트 공유 비밀이 아니라 공개키와 캡슐의 크기를 보아야 한다. 이 두 값이 다음 글에서 TLS 핸드셰이크 메시지에 들어간다.

## OpenSSL로 동작 확인

[12편 ECDH 실습]({{< ref "posts/tls-cryptography-12-ecc2#openssl-로-동작-확인" >}})에서처럼 Alice와 Bob이 얻은 공유 비밀 파일 두 개를 비교해 본다. 실험에는 OpenSSL 3.5.9를 사용하였다. ML-KEM은 OpenSSL 3.5부터 지원하므로, 아래의 `OPENSSL`에는 3.5 이상의 OpenSSL 실행 파일을 지정한다.

~~~sh
OPENSSL=openssl
"$OPENSSL" version
umask 077
cd "$(mktemp -d)"
~~~

~~~text
OpenSSL 3.5.9 29 Sep 2026 (Library: OpenSSL 3.5.9 29 Sep 2026)
~~~

### Alice의 개인키와 공개키 생성

Alice가 ML-KEM-768 개인키를 생성하고 공개키를 꺼낸다.

~~~sh
"$OPENSSL" genpkey -algorithm ML-KEM-768 -out alice.key
"$OPENSSL" pkey -in alice.key -pubout -out alice.pub
~~~

개인키 파일에 어떤 값이 들어 있는지 `-text`로 출력하여 항목별 바이트 수를 세어 본다.

~~~sh
"$OPENSSL" pkey -in alice.key -text -noout |
  awk '/^[a-z]+:$/ {if (name) print name, n; name = $1; n = 0; next}
       /^ +[0-9a-f]/ {gsub(/[ :]/, ""); n += length($0) / 2}
       END {print name, n}'
~~~

~~~text
seed: 64
dk: 2400
ek: 1184
~~~

앞에서 설명한 크기와 같다. seed는 $d$와 $z$를 합친 64바이트이고, dk는 2,400바이트의 개인키, ek는 1,184바이트의 공개키이다. dk 앞부분의 $\hat{\mathbf{s}}$와 ek 앞부분의 $\hat{\mathbf{t}}$는 NTT로 변환된 값이다. 특히 $\hat{\mathbf{s}}$를 출력해 보면 $-2$부터 $+2$의 작은 수가 아니라 0부터 3328 사이의 큰 수로 보인다.

### Bob의 캡슐화 (Encapsulation)

Bob은 Alice의 공개키만 받아 `-encap`으로 캡슐화한다. 생성한 두 파일 중 `capsule.bin`을 Alice에게 보내고, `bob.secret`은 Bob이 가진다.

~~~sh
"$OPENSSL" pkeyutl -encap -pubin -inkey alice.pub \
  -out capsule.bin -secret bob.secret
~~~

### Alice의 역캡슐화 (Decapsulation)

Alice는 캡슐과 자신의 개인키로 `-decap`을 실행한다. 비교하기 편하도록 이 실습에서는 두 역할을 같은 디렉토리에서 실행하였다.

~~~sh
"$OPENSSL" pkeyutl -decap -inkey alice.key \
  -in capsule.bin -secret alice.secret
cmp alice.secret bob.secret && printf 'same shared secret\n'
wc -c capsule.bin alice.secret bob.secret
~~~

~~~text
same shared secret
    1088 capsule.bin
      32 alice.secret
      32 bob.secret
    1152 total
~~~

캡슐은 1,088바이트, 공유 비밀은 32바이트로 앞의 표와 같다. `cmp`는 공유 비밀의 값을 출력하지 않고 두 파일의 내용이 같은지만 확인한다. 크기가 둘 다 32바이트인 것만으로는 내용이 같다고 할 수 없으며, `same shared secret`이 출력된 것은 `cmp`가 모든 바이트를 비교하여 일치했기 때문이다. `alice.pub`는 PEM 형식이라 헤더와 인코딩이 더해지므로 크기 비교에서 제외하였다.

Bob이 같은 공개키로 캡슐화를 한 번 더 실행하면 어떻게 될까?

~~~sh
"$OPENSSL" pkeyutl -encap -pubin -inkey alice.pub \
  -out capsule2.bin -secret bob2.secret
"$OPENSSL" pkeyutl -decap -inkey alice.key \
  -in capsule2.bin -secret alice2.secret
cmp alice2.secret bob2.secret && printf 'second encapsulation: same shared secret\n'
if ! cmp -s bob.secret bob2.secret; then
  printf 'different encapsulations: different shared secrets\n'
fi
~~~

~~~text
second encapsulation: same shared secret
different encapsulations: different shared secrets
~~~

두 번째에도 Alice와 Bob의 공유 비밀은 같았지만, 첫 번째와는 다른 값이었다. Bob이 캡슐화할 때마다 새로운 난수 $m$을 만들기 때문이다.

실제 통신에서는 공유 비밀을 상대방에게 보내거나 로그로 출력하지 않는다. 실험을 마치면 생성한 개인키와 공유 비밀 파일을 삭제한다. OpenSSL 명령의 각 옵션은 [pkeyutl 문서](https://docs.openssl.org/3.5/man1/openssl-pkeyutl/)에서 확인할 수 있다.

## 정리

16편의 원리에 실제 ML-KEM이 더한 것을 정리하면 다음과 같다.

| 더한 것 | 하는 일 |
| --- | --- |
| 나머지 연산 (mod 3329) | 계산값을 12비트로 고정하고, 오차가 섞인 나머지 연산 식을 만든다. 이 글의 예에서는 비밀이 작다는 조건으로 정답을 고른다 |
| 다항식 (Module-Lattice) | 256×256 블록을 다항식 하나로 표현하여, 768차원 행렬을 숫자 2,304개로 줄인다 |
| NTT | 다항식 곱셈을 빠르게 한다 |
| 시드 ($\rho$, $\sigma$, $r$) | 행렬과 작은 비밀, 오차를 32바이트 시드에서 만든다 |
| 압축 | 캡슐의 계수를 10비트, 4비트로 줄인다 |
| KEM 구성 | 256비트 $m$에서 공유 비밀 $K$를 만들고, 역캡슐화에서 다시 암호화하여 받은 캡슐과 비교한다 |

용어를 한 문장씩 정리하면 다음과 같다.

| 용어 | 한 문장 설명 |
| --- | --- |
| LWE | 공개된 $\mathbf{A}$와 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e} \bmod q$만 보고 비밀 $\mathbf{s}$를 찾는 문제. ML-KEM에서는 $\mathbf{s}$도 작은 수에서 고른다 |
| Module-Lattice | 행렬의 칸에 정수 대신 다항식을 넣어 만든 격자 |
| Module-LWE | Module-Lattice 위의 LWE. ML-KEM 안전성의 기반이며, ML-DSA는 관련된 다른 문제도 함께 이용한다 |
| KEM | 공개키로 캡슐을 만들어 보내고, 양쪽이 같은 공유 비밀을 계산하는 방식 |

OpenSSL을 이용하면 키 생성, 캡슐화, 역캡슐화의 세 명령으로 같은 공유 비밀을 얻을 수 있다. 다음 글에서는 ML-KEM과 X25519를 조합하여 실제 TLS 1.3 연결을 만들어 보기로 한다.
