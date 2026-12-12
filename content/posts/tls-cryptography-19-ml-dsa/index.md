---
title: "TLS/암호 알고리즘 쉽게 이해하기(19) - ML-DSA 서명과 검증"
date: "2026-12-11T08:00:00+09:00"
lastmod: "2026-12-11T08:00:00+09:00"
draft: false
authors: ["YSLee"]
tags: ["Cryptography", "PQC", "ML-DSA", "OpenSSL"]
categories: ["Security"]
series: ["TLS/암호 알고리즘 쉽게 이해하기"]
---

[이전 글]({{< ref "posts/tls-cryptography-18-hybrid-tls" >}})에서는 TLS 1.3의 하이브리드 키교환을 시험하였다. 그때 서버 인증에는 기존의 ECDSA 서명을 그대로 사용하였다. 이번 글에서는 서명을 ML-DSA(Module-Lattice-Based Digital Signature Algorithm)로 바꾸어 본다. 먼저 파일에 서명하고 검증한 뒤, TLS 1.3의 서버 인증에 ML-DSA를 사용해 본다.

[전자서명 글]({{< ref "posts/tls-cryptography-9-dsa" >}})에서 본 것처럼, Alice가 자기 개인키로 파일에 서명하면 Bob은 Alice의 공개키로 서명을 검증할 수 있다. 예를 들어 제조사가 펌웨어에 서명하여 배포하면, 장치는 미리 저장해 둔 제조사의 공개키로 서명을 검증한다.

장치가 파일을 받으면 두 가지를 확인해야 한다. 하나는 받은 내용이 배포할 때의 내용과 같은지이고, 다른 하나는 그 파일에 장치가 신뢰하는 제조사가 서명했는지이다. 첫 번째는 올바른 해시값을 미리 알고 있다면 받은 파일의 해시와 비교하여 확인할 수 있다. 하지만 파일과 해시를 같은 곳에서 받으면, 공격자가 둘을 함께 바꾸었을 때 알아낼 수 없다. 장치에 미리 저장해 둔 제조사의 공개키로 서명을 검증하면 두 가지를 한 번에 확인할 수 있다.

이 글에서는 펌웨어 파일 대신 텍스트 한 줄짜리 파일로 시험한다. 실제 장치에서도 절차는 같다. 서명하는 쪽은 배포할 파일에 서명하고, 검증하는 쪽은 받은 파일과 서명, 미리 저장한 공개키로 서명을 검증한다. 서명 검증에 통과한 파일만 설치 대상으로 삼고, 실제 제품에서는 대상 모델과 버전 같은 설치 조건도 함께 확인한다.

## 비밀을 보내지 않고 알고 있다는 것을 보여주기

[16편]({{< ref "posts/tls-cryptography-16-lattice#ml-dsa의-기본-원리-같은-형태의-키로-서명하기" >}})에서는 단순화한 2차원 예로 ML-DSA의 서명과 검증 원리를 알아보았다. 행렬 $\mathbf{A}$와 공개키 $\mathbf{t}=\mathbf{A}\mathbf{s}_1+\mathbf{s}_2$를 공개하고, 두 벡터 $\mathbf{s}_1$, $\mathbf{s}_2$는 비밀로 둔다. 이 공개키는 ML-KEM의 $\mathbf{t}=\mathbf{A}\mathbf{s}+\mathbf{e}$와 같은 형태이며, FIPS 204를 따라 비밀 $\mathbf{s}$를 $\mathbf{s}_1$, 오차 $\mathbf{e}$를 $\mathbf{s}_2$로 부른다. 서명과 검증은 다음 순서로 진행한다. 기호는 16편과 같이 행렬은 굵은 대문자, 벡터는 굵은 소문자, 숫자는 보통 글자로 쓴다.

| 단계 | 하는 사람 | 계산 |
| --- | --- | --- |
| 1 | Alice | 임의의 벡터 $\mathbf{y}$를 골라 $\mathbf{w}=\mathbf{A}\mathbf{y}$를 계산한다 |
| 2 | Alice | 메시지와 $\mathbf{w}$의 대략값을 해시하여 도전값(challenge) $c$를 정한다 |
| 3 | Alice | $\mathbf{z}=\mathbf{y}+c\mathbf{s}_1$을 계산하여 $(c,\mathbf{z})$를 서명으로 보낸다 |
| 4 | Bob | $\mathbf{A}\mathbf{z}-c\mathbf{t}=\mathbf{w}-c\mathbf{s}_2$를 계산한다. $c\mathbf{A}\mathbf{s}_1$이 지워지고 작은 오차 항 $-c\mathbf{s}_2$만 남는다 |
| 5 | Bob | 2단계와 같은 방법으로 메시지와 다시 구한 대략값을 해시하여 같은 $c$가 나오는지 확인한다 |

Bob은 $\mathbf{s}_1$을 모르지만 공개키와 서명만으로 Alice가 계산한 $\mathbf{w}$의 대략값을 다시 만들 수 있다. 도전값 $c$는 메시지를 넣어 계산한 해시이므로, Bob이 다른 파일로 검증하면 해시 결과가 $c$와 달라져 검증에 실패한다. 아래에서 파일의 한 글자를 바꾸어 이를 확인한다.

실제 ML-DSA는 2차원 벡터 대신 다항식 벡터를 사용하고, $c$도 작은 숫자가 아니라 해시값에서 만든 다항식이다. 공개키에는 시드와 $\mathbf{t}$의 상위 부분을 넣고, 서명에는 $c$를 만드는 해시값과 $\mathbf{z}$, 대략값을 복원하는 보정 정보(hint)가 들어간다. 각 부분의 크기는 뒤의 파라미터 절에서 본다. 서명 과정에는 $\mathbf{z}$가 비밀에 관한 정보를 드러내지 않도록 일부 후보를 버리고 다시 계산하는 절차도 들어 있다. 아래의 OpenSSL 명령은 이 과정을 내부에서 처리한다([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) §5, §6).

ML-KEM과 ML-DSA는 공개키와 개인키로 하는 일이 다르다.

| | 공개키를 쓰는 사람 | 개인키를 쓰는 사람 |
| --- | --- | --- |
| ML-KEM (17편) | Bob: Alice의 공개키로 공유 비밀과 캡슐 생성 | Alice: 캡슐에서 같은 공유 비밀 계산 |
| ML-DSA (이 글) | Bob: Alice의 공개키로 서명 검증 | Alice: 파일에 서명 |

ML-KEM에서는 Bob이 Alice의 공개키로 공유 비밀과 캡슐을 만들어 캡슐만 보내고, Alice는 개인키로 캡슐에서 같은 공유 비밀을 계산한다. ML-DSA에서는 Alice가 개인키로 서명을 만들고, Bob이 공개키로 그 서명을 확인한다.

## OpenSSL로 서명하고 검증하기

OpenSSL 3.5.9로 같은 파일을 ML-DSA와 ECDSA로 각각 서명해 본다. ML-DSA는 OpenSSL 3.5부터 지원하므로, `openssl version`이 3.5보다 낮게 나오면 아래의 `OPENSSL`에 3.5 이상의 실행 파일 경로를 지정한다. 먼저 시험용 디렉토리와 파일 두 개를 만든다. `changed.txt`는 `firmware.txt`에서 버전 숫자만 바꾼 파일이다.

~~~sh
# 사용할 openssl 명령과 버전 확인
OPENSSL=openssl
"$OPENSSL" version

# 시험용 디렉토리를 만들고 이동한다.
# umask 077: 새로 만드는 파일과 디렉토리는 자신만 접근할 수 있다.
umask 077
PQC_SIGN_LAB="$(mktemp -d)"
cd "$PQC_SIGN_LAB"
printf 'lab directory: %s\n' "$PQC_SIGN_LAB"

# 서명할 파일과, 버전 숫자만 바꾼 파일 생성
printf 'firmware v1\n' > firmware.txt
printf 'firmware v2\n' > changed.txt
~~~

ML-DSA-44 키를 만들고 개인키로 파일에 서명한 뒤, 공개키로 원본 파일과 바꾼 파일을 각각 검증한다. `-rawin`은 미리 계산한 해시값이 아니라 파일 내용 자체를 입력한다는 옵션이다. ML-DSA는 메시지 전체를 받아 내부에서 해시하므로, OpenSSL 3.5에서는 ML-DSA에 이 옵션을 생략해도 같은 방법으로 서명하고 검증한다. 여기서는 파일 내용을 그대로 입력한다는 점을 드러내기 위해 붙였다.

~~~sh
# ML-DSA-44 개인키 생성
"$OPENSSL" genpkey -algorithm ML-DSA-44 -out mldsa.key
# 개인키에서 공개키를 꺼내 따로 저장
"$OPENSSL" pkey -in mldsa.key -pubout -out mldsa.pub
# 개인키로 firmware.txt에 서명
"$OPENSSL" pkeyutl -sign -rawin -inkey mldsa.key \
  -in firmware.txt -out mldsa.sig

# 공개키로 원본 파일의 서명 검증
"$OPENSSL" pkeyutl -verify -rawin -pubin -inkey mldsa.pub \
  -in firmware.txt -sigfile mldsa.sig
# 같은 서명과 공개키로 바꾼 파일을 검증
"$OPENSSL" pkeyutl -verify -rawin -pubin -inkey mldsa.pub \
  -in changed.txt -sigfile mldsa.sig
~~~

두 검증 명령의 출력은 다음과 같다. 두 번째 명령은 실패 메시지 앞에 OpenSSL의 오류 내용을 한 줄 더 출력한다.

~~~text
Signature Verified Successfully
...:error:030000EA:digital envelope routines:EVP_DigestVerify:provider signature failure:...
Signature Verification Failure
~~~

두 검증에서 공개키와 서명 파일은 같고, `-in`으로 주는 파일만 다르다. 파일 내용이 한 글자만 달라도 검증에 실패한다. 두 번째 명령은 실패를 나타내는 0이 아닌 종료 상태를 반환하므로, 스크립트에서 실행할 때는 이 실패가 예상한 결과라는 점에 주의한다. 실제 OTA 도구에서도 출력 문장이 아니라 검증 함수의 반환값이나 명령의 종료 상태로 성공 여부를 판단한다.

비교를 위해 [12편]({{< ref "posts/tls-cryptography-12-ecc2" >}})의 ECDSA와 같은 방법으로 같은 파일에 서명하고, 두 서명 파일의 크기를 비교한다.

~~~sh
# 비교용 P-256 ECDSA 개인키와 공개키 생성
"$OPENSSL" genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ecdsa.key
"$OPENSSL" pkey -in ecdsa.key -pubout -out ecdsa.pub
# SHA-256 해시를 ECDSA로 서명하고 검증
"$OPENSSL" dgst -sha256 -sign ecdsa.key -out ecdsa.sig firmware.txt
"$OPENSSL" dgst -sha256 -verify ecdsa.pub -signature ecdsa.sig firmware.txt
# 두 서명 파일의 크기 비교
wc -c mldsa.sig ecdsa.sig
~~~

~~~text
Verified OK
    2420 mldsa.sig
      71 ecdsa.sig
    2491 total
~~~

ML-DSA-44 서명은 항상 $2,420$바이트이다. ECDSA P-256 서명은 두 정수 $r$, $s$를 DER로 인코딩한 것이어서, 정수 값에 따라 실행할 때마다 길이가 조금씩 달라진다. 보통 70~72바이트이며 드물게 더 짧을 수 있다. ML-DSA-44 서명이 ECDSA 서명보다 30배 이상 크다. ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) · [OpenSSL pkeyutl](https://docs.openssl.org/3.5/man1/openssl-pkeyutl/))

## ML-DSA 파라미터와 보안 강도

ML-DSA에는 보안 수준이 다른 세 가지 파라미터가 있으며, 위에서 사용한 것은 ML-DSA-44이다. 여기서는 보안 수준을 나타내는 보안 범주가 무엇인지, 파라미터에 따라 무엇이 달라지는지 알아본다.

### 보안 범주

NIST는 양자내성암호의 보안 수준을 보안 범주(security category) 1부터 5로 나타낸다. 각 범주에는 기준이 되는 공격이 있다. 예를 들어 어떤 파라미터가 범주 3이라는 것은, 알려진 공격 방법으로 분석했을 때 그 파라미터를 깨는 데 AES-192의 키를 찾는 것 이상의 계산이 필요하다고 평가되었다는 뜻이다. 계산량은 양자컴퓨터를 이용한 공격까지 고려하여 비교하며, 번호가 클수록 강하다.

| 보안 범주 | 기준이 되는 공격 | 고전 컴퓨터의 계산량 | ML-KEM | ML-DSA |
| ---: | --- | ---: | --- | --- |
| 1 | AES-128의 키 찾기 | $2^{143}$ | ML-KEM-512 | |
| 2 | 256비트 해시(SHA-256 등)의 충돌 찾기 | $2^{146}$ | | ML-DSA-44 |
| 3 | AES-192의 키 찾기 | $2^{207}$ | ML-KEM-768 | ML-DSA-65 |
| 4 | 384비트 해시(SHA-384 등)의 충돌 찾기 | $2^{210}$ | | |
| 5 | AES-256의 키 찾기 | $2^{272}$ | ML-KEM-1024 | ML-DSA-87 |

계산량은 NIST가 추정한 고전 컴퓨터의 논리 게이트 수이며, 해시 충돌은 SHA3를 기준으로 추정한 값이다. NIST는 표준화 후보를 평가할 때 범주 1~3이면 가까운 미래까지 충분한 보안을 제공할 것으로 보았고, 예상하지 못한 공격 기법이나 계산 기술의 발전에 대비하여 범주 3보다 높은 파라미터도 마련하도록 권고하였다. ([NIST 보안 범주 기준](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization/evaluation-criteria/security-%28evaluation-criteria%29) · [FIPS 204 Table 1](https://nvlpubs.nist.gov/nistpubs/fips/NIST.FIPS.204.pdf#page=25))

기존 알고리즘의 보안 강도는 NIST SP 800-57에서 비트 수로 나타낸다. 보안 범주를 비트 수로 정확하게 바꿀 수는 없지만, 각 범주의 기준 공격을 기존 보안 강도로 나누면 범주 1과 2는 128비트, 범주 3과 4는 192비트, 범주 5는 256비트 수준과 비교할 수 있다.

| 비교 기준 | 기존 서명 알고리즘 | ML-DSA |
| --- | --- | --- |
| 128비트 | ECDSA P-256, RSA-3072 | ML-DSA-44 |
| 192비트 | ECDSA P-384, RSA-7680 | ML-DSA-65 |
| 256비트 | ECDSA P-521, RSA-15360 | ML-DSA-87 |

다만 기존 알고리즘의 보안 강도는 양자컴퓨터가 없을 때의 값이다. [15편]({{< ref "posts/tls-cryptography-15-pqc" >}})에서 본 것처럼 충분히 큰 양자컴퓨터가 있으면 RSA와 ECDSA는 쇼어 알고리즘으로 깨진다. 따라서 이 표는 양자컴퓨터가 없을 때 비슷한 계산량이 필요한 알고리즘을 대략 나란히 놓은 것이며, 같은 줄의 알고리즘이 같은 보안을 보장한다는 뜻은 아니다. 이 글에서 사용한 ML-DSA-44는 보안 범주 2이며, 이 비교에서는 ECDSA P-256과 같은 128비트급에 놓인다. ([NIST SP 800-57 Part 1](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) Table 2)

### 파라미터별 차이

세 파라미터는 같은 계산 과정을 사용하고, 행렬과 벡터의 크기, 비밀 계수의 범위, 도전값과 보정 정보의 크기 등이 다르다. 이름의 44, 65, 87은 행렬 $\mathbf{A}$의 크기 $k\times\ell$을 뜻한다. 표의 비밀 계수는 $\mathbf{s}_1$, $\mathbf{s}_2$의 계수가 가질 수 있는 범위로, $\pm2$는 $-2$부터 $+2$까지의 정수를 뜻한다.

| 파라미터 | 범주 | $k\times\ell$ | 비밀 계수 | 공개키 | 개인키 | 서명 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ML-DSA-44 | 2 | 4×4 | $\pm2$ | 1,312 B | 2,560 B | 2,420 B |
| ML-DSA-65 | 3 | 6×5 | $\pm4$ | 1,952 B | 4,032 B | 3,309 B |
| ML-DSA-87 | 5 | 8×7 | $\pm2$ | 2,592 B | 4,896 B | 4,627 B |

$\mathbf{A}$의 각 칸은 [17편]({{< ref "posts/tls-cryptography-17-ml-kem" >}})의 ML-KEM과 같이 계수 256개짜리 다항식이다. 따라서 ML-DSA-44의 $\mathbf{A}$를 정수 행렬로 펼치면 $1{,}024\times1{,}024$ 행렬이 된다. 비밀 $\mathbf{s}_1$은 다항식 $\ell$개, $\mathbf{s}_2$와 공개키 $\mathbf{t}$는 다항식 $k$개로 이루어진다. 세 파라미터는 행렬과 비밀 벡터의 크기 등을 늘려 더 높은 보안 범주를 목표로 설계되었고, 그만큼 키와 서명도 커진다.

공개키와 서명의 크기는 다음과 같이 나뉜다. ML-DSA는 ML-KEM과 달리 $q=8{,}380{,}417$(23비트)을 사용한다. [16편]({{< ref "posts/tls-cryptography-16-lattice" >}})에서 본 것처럼 공개키에는 $\mathbf{t}$의 각 계수를 반올림하여 하위 13비트를 떼어 낸 상위 부분만 계수당 10비트로 넣고, 서명에는 보정 정보(hint)를 함께 넣는다.

| 데이터 | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
| --- | ---: | ---: | ---: |
| 공개키: 시드 $\rho$ | 32 | 32 | 32 |
| 공개키: $\mathbf{t}$의 상위 비트 | $4\times320=1{,}280$ | $6\times320=1{,}920$ | $8\times320=2{,}560$ |
| 서명: $c$를 만드는 해시값 | 32 | 48 | 64 |
| 서명: $\mathbf{z}$ | $4\times576=2{,}304$ | $5\times640=3{,}200$ | $7\times640=4{,}480$ |
| 서명: 보정 정보 | 84 | 61 | 83 |

$\mathbf{t}$의 다항식 하나는 계수 256개를 10비트씩 저장하므로 320바이트이다. $\mathbf{z}$의 계수는 ML-DSA-44에서 18비트, 나머지 두 파라미터에서 20비트로 저장하므로 다항식 하나가 576바이트 또는 640바이트이다. 서명의 대부분은 $\mathbf{z}$이므로, 서명 크기는 $\mathbf{z}$의 다항식 수 $\ell$에 따라 늘어난다. 표의 개인키 크기는 표준에서 정한 확장된 형태의 크기이다. 키 생성에 쓴 32바이트 시드만 저장하고 필요할 때 개인키를 다시 만드는 구현도 있으므로, 실제 키 파일의 크기는 저장 형식에 따라 다르다.

키를 만들 때 쓰는 난수 생성기의 강도도 파라미터에 맞추어야 한다. FIPS 204는 ML-DSA-65에 192비트, ML-DSA-87에 256비트 이상의 강도를 요구한다. ML-DSA-44에는 128비트 이상을 요구하고 192비트 이상을 권장한다. 128비트 이상 192비트 미만의 난수 생성기를 쓰면 ML-DSA-44의 보안 범주는 2에서 1로 낮아진다. 장치에서 직접 키를 만든다면 난수 생성기의 강도도 함께 확인한다. ([FIPS 204 §3.6.1](https://nvlpubs.nist.gov/nistpubs/fips/NIST.FIPS.204.pdf#page=22))

펌웨어 업데이트라면 공개키는 장치에 한 번 저장하고, 서명은 업데이트 파일마다 붙는다. 따라서 공개키 크기는 장치의 저장 공간에, 서명 크기는 업데이트 파일과 다운로드 크기에 더해진다. 실제 파일에서는 PEM 인코딩이나 패키지 헤더가 더해질 수 있다. 어떤 파라미터를 쓸지는 크기뿐 아니라 제품의 보안 요구 수준과 상대 구현의 지원 여부도 보고 정한다. ([FIPS 204의 키와 서명 크기 표](https://nvlpubs.nist.gov/nistpubs/fips/NIST.FIPS.204.pdf#page=26))

### 파라미터별 계산 속도

`openssl speed`로 세 파라미터와 ECDSA P-256의 계산 속도를 비교할 수 있다. 앞의 명령을 실행한 터미널에서 계속 실행한다.

~~~sh
# ML-DSA 세 파라미터와 ECDSA P-256의 계산 속도 측정 (항목마다 3초)
"$OPENSSL" speed -seconds 3 ML-DSA-44 ML-DSA-65 ML-DSA-87 ecdsap256
~~~

Apple M2 Max PC에서 OpenSSL 3.5.9로 한 번 측정한 초당 처리 횟수를 반올림하면 다음과 같다. 값과 비율은 CPU와 빌드 옵션에 따라 달라진다.

| 알고리즘 | 키 생성 | 서명 | 검증 |
| --- | ---: | ---: | ---: |
| ML-DSA-44 | 16,000 | 2,900 | 14,800 |
| ML-DSA-65 | 8,800 | 1,800 | 9,600 |
| ML-DSA-87 | 6,300 | 1,500 | 6,100 |
| ECDSA P-256 | | 62,000 | 20,000 |

- 파라미터가 커질수록 모든 계산이 느려진다. 검증은 ML-DSA-44에서 ML-DSA-87로 가면 약 2.4배 느려진다.
- 서명은 검증보다 몇 배 느리다. 서명 중에 후보를 버리고 다시 계산하는 일이 있기 때문이다. FIPS 204는 평균 반복 횟수를 ML-DSA-44 4.25회, ML-DSA-65 5.1회, ML-DSA-87 3.85회로 제시한다. 그래서 서명 시간은 실행할 때마다 달라진다. ML-DSA-87은 반복 한 번의 계산량이 크지만 평균 반복 횟수가 적어서, ML-DSA-65와 서명 속도 차이가 작다.
- ECDSA P-256과 비교하면 ML-DSA-44의 검증 처리량은 약 75% 수준이고, 서명은 20배 정도 느리다.

펌웨어 업데이트처럼 서명은 서버에서 하고 장치는 검증만 하는 경우에는 검증 속도와 공개키 크기가 중요하다. 임베디드 장치에서는 PC보다 훨씬 느리고 비율도 달라질 수 있으므로, 표는 대략적인 비교로만 보고 실제 장치에서 다시 측정한다.

## 인증서 서명과 서버의 서명

[14편]({{< ref "posts/tls-cryptography-14-x509" >}})에서 본 것처럼 인증기관(CA)은 서버의 이름과 공개키가 들어 있는 인증서에 서명한다. TLS 1.3에서 서버는 이 인증서를 보낸 뒤, 그때까지 주고받은 핸드셰이크 메시지의 해시에 TLS가 정한 문자열을 붙인 값을 자기 개인키로 서명하여 보낸다. 이 서명을 담은 메시지가 `CertificateVerify`이다([RFC 9846 §4.5.2](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.5.2)).

두 서명을 비교하면 다음과 같다.

| 서명하는 쪽과 시점 | 서명에 쓰는 키 | 클라이언트가 확인하는 내용 |
| --- | --- | --- |
| CA: 인증서를 발급할 때 | CA 개인키 | 신뢰하는 CA가 서버의 이름과 공개키가 적힌 인증서에 서명했는지 |
| 서버: 인증서로 인증하는 핸드셰이크마다 | 인증서의 서버 공개키에 대응하는 서버 개인키 | 접속한 서버가 그 개인키로 이번 핸드셰이크에 서명했는지 |

CA의 서명은 인증서를 발급할 때 한 번 만들어지고, 서버는 그 인증서를 유효 기간 동안 여러 연결에 사용한다. 서버의 서명은 인증서로 인증하는 핸드셰이크마다 그 핸드셰이크의 메시지에 대해 새로 만든다. 세션 재개처럼 인증서를 보내지 않는 연결에서는 이 서명도 만들지 않는다. 두 서명은 서로 다른 키로 만들기 때문에 알고리즘도 다를 수 있다.

### 서버 인증서 발급

RSA 키를 쓰는 CA를 만들고, 앞에서 만든 두 개인키 `ecdsa.key`와 `mldsa.key`로 서버 인증서를 하나씩 발급한다. 두 인증서는 같은 RSA CA로 발급하고, 인증서에 들어가는 서버 공개키의 종류를 다르게 한다. 시험 편의를 위해 파일 서명에 쓴 키를 다시 사용하지만, 제품에서는 펌웨어 서명 키와 TLS 서버 키를 용도별로 따로 둔다.

~~~sh
# RSA 2048비트 CA 개인키와 자체 서명 CA 인증서 생성
"$OPENSSL" genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca.key
"$OPENSSL" req -new -x509 -key ca.key -sha256 -days 2 -subj '/CN=Lab CA' \
  -addext 'basicConstraints=critical,CA:TRUE' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign' -out ca.crt

# 두 서버 개인키로 각각 발급 요청(CSR)을 만들고,
# CA 개인키로 서명하여 서버 인증서 발급
for k in ecdsa mldsa; do
  "$OPENSSL" req -new -key "$k.key" -subj '/CN=localhost' \
    -addext 'subjectAltName=DNS:localhost' -out "$k-server.csr"
  "$OPENSSL" x509 -req -in "$k-server.csr" -CA ca.crt -CAkey ca.key \
    -CAcreateserial -sha256 -days 2 -copy_extensions copy -out "$k-server.crt"
done

# CA 인증서로 두 서버 인증서와 이름(localhost) 검증
"$OPENSSL" verify -CAfile ca.crt -verify_hostname localhost \
  ecdsa-server.crt mldsa-server.crt

# 각 인증서의 서명 방식과 공개키 종류 출력
for c in ecdsa-server.crt mldsa-server.crt; do
  echo "$c"
  "$OPENSSL" x509 -in "$c" -noout -text |
    awk '/Signature Algorithm:|Public Key Algorithm:/'
done
~~~

~~~text
ecdsa-server.crt: OK
mldsa-server.crt: OK
ecdsa-server.crt
        Signature Algorithm: sha256WithRSAEncryption
            Public Key Algorithm: id-ecPublicKey
    Signature Algorithm: sha256WithRSAEncryption
mldsa-server.crt
        Signature Algorithm: sha256WithRSAEncryption
            Public Key Algorithm: ML-DSA-44
    Signature Algorithm: sha256WithRSAEncryption
~~~

`ecdsa-server.csr`와 `mldsa-server.csr`는 서버가 CA에 보내는 인증서 발급 요청(CSR) 파일이다. 서버는 이름과 공개키를 넣은 CSR을 자기 개인키로 서명하고, 개인키는 서버에만 남는다. 명령을 실행할 때 나오는 `Certificate request self-signature ok`는 이 CSR 서명을 확인했다는 뜻이다. CA는 요청 내용을 바탕으로 인증서 본문을 만들고 `ca.key`로 서명하여 발급한다.

출력에서 `Signature Algorithm`은 CA가 인증서에 서명한 방식이고, `Public Key Algorithm`은 인증서에 들어 있는 서버 공개키의 종류이다. 두 인증서 모두 CA의 서명은 `sha256WithRSAEncryption`이고, 서버 공개키는 각각 EC(P-256)와 ML-DSA-44이다. `Signature Algorithm`이 두 번 나오는 것은 인증서 본문 안과 바깥의 서명 부분에 같은 알고리즘 식별자가 한 번씩 들어 있기 때문이다.

### ECDSA와 ML-DSA 서버 서명 비교

서버 하나에 두 인증서를 모두 설정하고, 클라이언트가 허용하는 서명 방식을 바꾸어 접속한다. 서버는 클라이언트가 허용한 서명 방식에 맞는 인증서를 골라 보내고, 그 인증서의 개인키로 `CertificateVerify`에 담을 서명을 만든다. 같은 터미널에서 서버를 띄운다.

~~~sh
# 127.0.0.1:8444에서 TLS 1.3 서버 시작
# -cert/-key: ECDSA 서버 인증서와 개인키
# -dcert/-dkey: 추가 인증서로 ML-DSA 서버 인증서와 개인키
"$OPENSSL" s_server -accept 127.0.0.1:8444 -www -tls1_3 \
  -cert ecdsa-server.crt -key ecdsa.key \
  -dcert mldsa-server.crt -dkey mldsa.key
~~~

다른 터미널에서 처음에 출력한 디렉토리로 이동하여 접속한다. 아래의 `/path/to/signature-lab`은 그 실제 경로로 바꾸고, `OPENSSL`도 첫 번째 터미널과 같은 실행 파일로 지정한다. `-sigalgs`는 클라이언트가 ClientHello의 signature_algorithms 확장으로 보내는 서명 방식 목록이다. 여기서는 서버가 `CertificateVerify`에 쓸 서명을 ECDSA P-256 또는 ML-DSA-44로 제한한다.

~~~sh
# 서버를 띄운 터미널에서 출력한 디렉토리로 이동
cd '/path/to/signature-lab'
OPENSSL=openssl

# 서버에 접속하여 협상 결과를 요약하여 출력하는 함수
# - ca.crt를 신뢰하는 CA로, localhost를 서버 이름으로 검증
# - 검증에 실패하면 연결을 중단
# - </dev/null: 핸드셰이크가 끝나면 바로 종료
probe_sig() {
  "$OPENSSL" s_client -connect 127.0.0.1:8444 -tls1_3 \
    -servername localhost -verify_hostname localhost \
    -verify_return_error -CAfile ca.crt -brief "$@" </dev/null
}

# 1. 서버 서명으로 ECDSA P-256만 허용
probe_sig -sigalgs ecdsa_secp256r1_sha256
# 2. 서버 서명으로 ML-DSA-44만 허용
probe_sig -sigalgs mldsa44
~~~

OpenSSL 3.5.9의 출력에서 비교할 부분만 뽑으면 다음과 같다.

~~~text
Protocol version: TLSv1.3
Peer certificate: CN=localhost
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768

Protocol version: TLSv1.3
Peer certificate: CN=localhost
Signature type: mldsa44
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
~~~

`Signature type`은 `CertificateVerify`에 담긴 서버 서명의 방식이다. 1번은 18편과 같은 ECDSA 서명이고, 2번은 서버가 ML-DSA-44로 서명하였다. 두 연결 모두 `Verification: OK`이므로 인증서에 들어 있는 CA의 RSA 서명도 검증되었다.

`-sigalgs` 목록은 인증서용 목록(signature_algorithms_cert)을 따로 보내지 않으면 인증서 체인의 서명에도 적용된다. 이 목록에는 RSA가 없지만, 서버는 목록에 맞는 체인이 없으면 다른 체인을 보낼 수 있다. 이 시험에서 OpenSSL 클라이언트는 신뢰하는 RSA CA의 서명을 검증하여 연결을 진행하였다. 클라이언트가 이런 체인을 받아들일지는 구현에 따라 다르다. ([RFC 9846 §4.3.3](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.3.3) · [§4.5.1.2](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.5.1.2))

키교환은 OpenSSL 3.5의 기본 설정에 따라 두 연결 모두 18편의 `X25519MLKEM768`이 선택되었다. 따라서 2번 연결에서는 키교환과 서버 서명에 모두 양자내성 알고리즘을 사용한다. 다만 서버 인증서에 들어 있는 CA의 서명은 여전히 RSA이다.

### Certificate와 CertificateVerify의 크기

18편처럼 `-msg`를 추가하면 핸드셰이크 메시지의 길이를 볼 수 있다. 같은 클라이언트 터미널에서 두 서명 방식으로 다시 접속하여, 서버가 보낸 `Certificate`와 `CertificateVerify`의 길이를 비교한다.

~~~sh
# 두 서명 방식으로 접속하여 서버의 Certificate, CertificateVerify 길이 출력
for sa in ecdsa_secp256r1_sha256 mldsa44; do
  printf '%s\n' "$sa"
  probe_sig -sigalgs "$sa" -msg 2>&1 |
    awk '/^<<< .*Handshake \[length [0-9a-f]+\], Certificate(Verify)?$/'
done
~~~

한 번 실행한 예시는 다음과 같다.

~~~text
ecdsa_secp256r1_sha256
<<< TLS 1.3, Handshake [length 0251], Certificate
<<< TLS 1.3, Handshake [length 0050], CertificateVerify
mldsa44
<<< TLS 1.3, Handshake [length 072c], Certificate
<<< TLS 1.3, Handshake [length 097c], CertificateVerify
~~~

`-msg`의 길이는 16진수이며, 핸드셰이크 메시지의 헤더 4바이트(메시지 종류 1바이트, 길이 3바이트)를 포함한다. 위 예시의 길이를 10진수로 바꾸면 다음과 같다.

| 메시지 | ECDSA P-256 | ML-DSA-44 | 늘어난 크기 |
| --- | ---: | ---: | ---: |
| `Certificate` | 593 B | 1,836 B | 1,243 B |
| `CertificateVerify` | 80 B | 2,428 B | 2,348 B |
| 합계 | 673 B | 4,264 B | 3,591 B |

- `Certificate`가 커진 주된 이유는 인증서에 들어 있는 서버 공개키가 P-256 비압축 공개키(65바이트)에서 ML-DSA-44 공개키(1,312바이트)로 바뀌었기 때문이다. 공개키 종류에 따라 알고리즘 식별자와 DER 인코딩도 조금 달라진다. 인증서 안의 CA 서명은 두 경우 모두 RSA 서명(256바이트)이다.
- `CertificateVerify`의 2,428바이트는 ML-DSA-44 서명 2,420바이트에 서명 방식(2바이트), 서명 길이(2바이트), 메시지 헤더(4바이트)를 더한 값이다.
- ECDSA 서명은 길이가 조금씩 달라지므로, ECDSA의 `CertificateVerify`는 보통 78~80바이트로 나온다. 인증서를 새로 발급하면 `Certificate`의 길이도 조금 달라질 수 있다.

CA의 RSA 서명 방식은 그대로 두고 서버의 키와 서명만 ML-DSA-44로 바꾸었는데도, 이 두 핸드셰이크 메시지의 길이가 합쳐서 약 3.6KB 늘었다. TLS 레코드와 TCP 헤더는 포함하지 않은 값이다. CA의 서명까지 ML-DSA로 바꾸면 인증서가 더 커지며, 이 문제는 다음 글에서 다룬다.

### 제품에서 확인할 항목

ML-DSA로 바꿀 때는 서명이 쓰이는 곳마다 따로 확인해야 한다. 파일 서명을 검증할 수 있는지, X.509 인증서의 ML-DSA 공개키와 서명을 처리할 수 있는지, TLS에서 ML-DSA 서명을 협상할 수 있는지는 각각 다른 기능이다. ([X.509의 ML-DSA 식별자 RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) · [TLS 1.3의 ML-DSA 사용 초안(Internet-Draft)](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/))

제품에서 시험할 때는 어디까지 확인했는지 구분하여 기록한다. OpenSSL로 파일 서명을 검증한 결과는 그 OpenSSL에서 ML-DSA를 사용할 수 있다는 뜻이다. HTTPS 서버 인증을 바꾸는 경우에는 실제 클라이언트에서 인증서의 이름과 체인이 검증되고, 핸드셰이크 서명에 원하는 방식이 선택되었는지까지 확인한다(OpenSSL에서는 `Signature type`). 펌웨어 서명은 장치에 설치된 검증 코드로 시험한다.

양자내성 서명 표준에는 해시 함수를 기반으로 하는 SLH-DSA([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final))도 있다. 도입할 때는 서명 크기와 구현의 지원 여부를 따로 확인한다.

## 정리

OpenSSL로 파일에 ML-DSA 서명을 하여, 원본 파일은 검증에 통과하고 한 글자를 바꾼 파일은 실패하는 것을 확인하였다. ML-DSA-44 서명은 2,420바이트로 ECDSA P-256 서명보다 30배 이상 크다. ML-DSA-44는 보안 범주 2로 기존 알고리즘의 128비트급(ECDSA P-256)과 비교할 수 있고, 보안 범주가 높은 ML-DSA-65와 ML-DSA-87은 키와 서명이 더 크고 계산이 느리다. TLS에서는 CA가 인증서에 하는 서명과 서버가 핸드셰이크마다 하는 서명이 따로 있으며, ML-DSA 서버 인증서를 사용하면 서버의 서명이 ML-DSA로 바뀌는 것을 확인하였다. 이 시험에서 서버가 보낸 `Certificate`와 `CertificateVerify`는 합쳐서 약 3.6KB 늘었다. 다음 글에서는 인증서의 공개키와 서명이 커질 때 생기는 문제를 살펴본다.
