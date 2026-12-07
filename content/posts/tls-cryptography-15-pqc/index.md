---
title: "TLS/암호 알고리즘 쉽게 이해하기(15) - RSA와 ECC 다음은? 양자내성암호"
date: "2026-12-04T08:00:00+09:00"
lastmod: "2026-12-05T08:00:00+09:00"
draft: false
authors: ["YSLee"]
tags: ["Cryptography", "TLS", "PQC"]
categories: ["Security"]
series: ["TLS/암호 알고리즘 쉽게 이해하기"]
---

이 시리즈의 이전 글을 쓰던 2023년만 하더라도 RSA 2048bits, ECC 256bits 이상을 사용하도록 권고하였으나, 3년이 지난 2026년 말에는 양자컴퓨팅에 더해 AI를 이용한 암호 분석 기술도 빠르게 발전하면서, 기존 암호 알고리즘을 언제까지 안전하게 사용할 수 있을지 다시 검토해야 할 시점에 이르렀다.

NIST는 2026년 12월 3일 발표에서 보안 위험이 큰 시스템을 우선으로 양자내성암호로의 전환을 기존 계획보다 적극적으로 앞당길 것을 권고하고, 양자컴퓨터에 취약한 기존 알고리즘의 사용 중단 일정을 앞당긴 개정안도 곧 발표할 예정이라고 밝혔다. ([NIST 발표 (2026-12-03)](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security))

[Let's Encrypt의 권고 사항 (2026-12-03)](https://letsencrypt.org/2026/12/03/crypto-algorithms)에서도 같은 흐름을 볼 수 있다. 기존 암호 알고리즘으로 서버 인증서를 요청하는 ACME 클라이언트에 기본 키 크기를 RSA 3072bits, ECDSA 384bits(P-384)로 늘릴 것을 권고하고, 이와 함께 ML-DSA를 사용하는 양자내성 인증서의 도입을 준비한다는 내용이다.

TLS 1.2를 예로 들면, 암호화 통신에 사용되는 암호 알고리즘의 역할을 크게 다음 세 가지로 나누어 볼 수 있다.

- ECDHE(ECDH 기반) 등의 키 교환
- RSA, ECDSA 등의 전자서명을 이용한 상대방 인증 (인증서 검증 및 개인키 소유 여부 확인)
- AES 등의 대칭키 암호화를 이용한 통신 데이터 보호

AES와 같은 대칭키 암호도 양자컴퓨팅의 영향을 받지만, RSA나 ECC에 비해 상대적으로 그 영향이 작다고 알려져 있다. 최근 보안상 우려가 큰 것은 RSA의 소인수분해와 ECC의 이산로그 등 수학적으로 역연산이 어렵다는 성질에 기반한 키 교환과 전자서명이다.

만일 사람들이 예상하는 것보다 이른 시점에 이러한 수학적 문제를 실제 사용 중인 키의 크기에서도 현실적인 시간 안에 풀 수 있게 된다면, 암호화 통신 전반에 큰 혼란이 생길 수 있다. 이 중 특히 먼저 대응해야 할 것이 ECDHE와 같은 키 교환 방식이다.

TLS에서 전자서명은 주로 연결을 맺는 시점에 상대방을 인증하는 데 사용하므로, 언젠가 서명을 위조할 수 있게 된다면 그 시점 이후에 맺는 연결의 신뢰도부터 문제가 된다. 즉, 나중에 전자서명을 위조할 수 있게 되더라도 그것만으로 과거에 암호화된 통신 데이터가 해독되는 것은 아니다.

하지만 ECDHE 키 교환 방식의 경우에는 지금 통신하는 데이터도 미래에 해독될 위험이 있다. 이를 Harvest Now, Decrypt Later(HNDL) 공격이라고 한다. 당장 해독할 수 없더라도 핸드셰이크와 암호화된 통신 데이터를 모두 저장해 두었다가, 향후에 기록된 키 교환의 공개값으로 공유 비밀을 구할 수 있게 되면 과거의 통신까지 해독할 수 있는 것이다. 아직 수년간 기밀로 유지되어야 하는 정보가 예상보다 훨씬 이른 시점에 유출될 수 있다는 데 문제가 있다. ([RFC 9958, §7](https://www.rfc-editor.org/rfc/rfc9958.html#section-7))

ECDHE에서는 연결할 때마다 임시 키를 사용한다. 연결에서 사용한 임시 키와 세션 키 등을 안전하게 삭제하였다면, 서버 인증서에 대응하는 개인키가 나중에 유출되더라도 과거 통신 내용을 보호할 수 있다. 이를 순방향 비밀성(Forward Secrecy)이라고 한다. 하지만 ECDH의 수학적 문제 자체를 풀 수 있게 된다면 기록해 둔 키 교환의 공개값에서 공유 비밀을 구할 수 있으므로, 이런 경우까지 보호할 수 있는 것은 아니다. ([RFC 9846, Appendix F.1](https://www.rfc-editor.org/rfc/rfc9846.html#appendix-F.1))

TLS 1.2의 `TLS_RSA_WITH_AES_128_GCM_SHA256`처럼 RSA로 비밀값을 직접 전달하는 방식은 순방향 비밀성을 제공하지 않으므로, 서버의 RSA 개인키가 나중에 유출되거나 RSA의 소인수분해 문제를 풀 수 있게 되면 과거의 통신 내용도 해독될 수 있다. TLS 1.3에서는 이와 같은 RSA 키 교환을 제거하였다. ([RFC 8446, §1.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-1.2))


## RSA, ECC의 키 길이를 더 늘리면 되지 않을까?

앞에서 Let's Encrypt가 인증서를 발급받을 때 RSA 2048bits에서 3072bits로, ECDSA 256bits에서 384bits로 기본 키 길이를 늘릴 것을 권고한다고 하였다. 그렇다면 키 길이를 계속 늘려 나가는 것으로 대응할 수는 없을까?

[8편에서 설명한 RSA]({{< ref "posts/tls-cryptography-8-rsa" >}})는 큰 수를 소인수분해하기 어렵다는 성질을 이용한다. 예를 들어 $17 \times 23$을 계산하면 $391$이 된다. 두 수를 이미 알고 있으면 곱하는 것은 쉽지만, 결과인 $391$만 알고 두 소수를 찾아내려면 추가 계산이 필요하다. 실제 RSA에서 사용하는 수는 이보다 매우 크므로 소인수분해하는 데에도 많은 계산량이 필요하다.

[11편에서 설명한 ECC]({{< ref "posts/tls-cryptography-11-ecc" >}})도 유사한 원리를 이용한다. 타원곡선 위의 점 $G$에 비밀 숫자 $d$를 곱하여 공개키 $P=dG$를 계산하는 것은 쉽다. 하지만 $G$와 $P$를 알고 이때 사용한 숫자 $d$를 역으로 찾아내는 것은 어렵다. 이를 타원곡선 이산로그 문제라고 한다.

기존 컴퓨터를 기준으로 NIST가 정리한 키 길이에 따른 보안 강도를 보면 다음과 같다.

| 알고리즘 | 키 길이 | 보안 강도 |
| --- | ---: | ---: |
| RSA | 2048bits | 112bits |
| RSA | 3072bits | 128bits |
| ECC (P-256) | 256bits | 128bits |
| ECC (P-384) | 384bits | 192bits |

([NIST SP 800-57 Part 1 Rev. 5, Table 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf#page=67))

보안 강도(Security Strength)는 암호를 풀기 위해 필요할 것으로 예상되는 계산량을 비트 단위로 나타낸 것이다. 위 표를 보면 RSA 3072bits와 ECC 256bits는 모두 128bits의 보안 강도로 평가된다. 사용하는 알고리즘에 따라 키 길이와 보안 강도의 관계가 다름을 알 수 있다.

위 표에서 보듯 해당 알고리즘의 키 길이를 늘리면 보안 강도를 높일 수 있으므로, 기존 컴퓨터를 이용한 암호 분석 기술의 발전에 대응하는 방법이 될 수 있다. 다만 키 길이를 늘리면 통신 데이터 중 공개키나 서명에 필요한 공간, 그리고 암호 연산에 필요한 자원도 증가할 수 있다.

양자컴퓨팅에서는 문제의 성격이 달라진다. 충분히 강력한 양자컴퓨터가 만들어지면 쇼어 알고리즘(Shor's Algorithm)으로 RSA의 소인수분해 문제와 ECC의 이산로그 문제를 효율적으로 풀 수 있다는 것이 알려져 있다. 기존 컴퓨터에서 알려진 공격 방법은 키 길이가 길어질수록 필요한 계산량이 매우 빠르게 증가한다. 반면 쇼어 알고리즘은 키 길이가 $n$이면 필요한 계산량이 $n$에 대한 다항식(예를 들어 $n^3$과 같은 형태)으로 증가하는 알고리즘이다. 키 길이를 늘리면 양자컴퓨터에도 더 많은 자원이 필요하지만, RSA와 ECC가 각각 의존하는 수학적 문제를 풀 수 있게 된다는 근본적인 위험은 그대로 존재한다. 일반적인 키 길이 확장만으로 이 문제에 대응하기 어려운 이유이다. ([쇼어의 논문](https://arxiv.org/abs/quant-ph/9508027), [RFC 9958, Asymmetric Cryptography](https://www.rfc-editor.org/rfc/rfc9958.html#section-3.2))

그래서 기존 암호의 키 길이를 늘리면서도, 기존 컴퓨터와 양자컴퓨터 모두에서 효율적으로 풀기 어렵다고 여겨지는 다른 수학적 문제를 이용한 새로운 암호 알고리즘으로의 전환이 필요한 것이다.

## NIST의 양자내성암호(Post-Quantum Cryptography, PQC) 표준화

미국 국립표준기술연구소(National Institute of Standards and Technology, NIST)에서는 이미 2016년부터 양자컴퓨팅의 발전에 대비하여 양자내성암호(Post-Quantum Cryptography, PQC)의 표준화를 진행해 왔다.

특정 암호 알고리즘을 미리 정해 놓고 진행한 것이 아니라 전 세계의 암호 연구자들로부터 새로운 알고리즘을 제안받고, 이를 공개하여 여러 차례의 검증 절차를 거쳐 후보를 좁혀 나갔다. 주요 진행 과정은 다음과 같다.

- 2016년 12월 - 새로운 양자내성암호 알고리즘의 제안을 공식적으로 요청
- 2017년 - 총 82개의 제안을 받아 이 중 69개를 1차 후보로 선정
- 2019년 - 26개를 2차 후보로 선정
- 2020년 - 최종 후보 7개와 대안 후보 8개를 선정
- 2022년 7월 - 우선적으로 표준화할 4개의 알고리즘을 발표
- 2024년 8월 13일 - 이 중 3개 알고리즘의 표준(FIPS 203, 204, 205)을 최종 발표

약 8년에 걸쳐 기존 컴퓨터와 양자컴퓨터를 이용한 공격에 대한 안전성, 키와 서명의 크기, 다양한 컴퓨팅 환경에서의 성능 등을 검토해 온 것이다. ([NIST 표준화 진행 과정](https://csrc.nist.gov/Projects/post-quantum-cryptography/workshops-and-timeline))

2024년 발표된 3개의 표준을 기존 암호 알고리즘과 비교하여 보면 다음과 같다.

| NIST 표준 | 양자내성암호 알고리즘 | 기존 후보 이름 | 용도 |
| --- | --- | --- | --- |
| FIPS 203 | [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) | CRYSTALS-Kyber | 키 설정 (DH, ECDH 등의 역할) |
| FIPS 204 | [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) | CRYSTALS-Dilithium | 전자서명 (RSA, ECDSA 등의 역할) |
| FIPS 205 | [SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final) | SPHINCS+ | 전자서명 (해시 기반) |

ML-KEM과 ML-DSA에서 ML은 Module-Lattice를 의미한다. KEM은 Key Encapsulation Mechanism(키 캡슐화 방식), DSA는 Digital Signature Algorithm(전자서명 알고리즘)의 약자이다. ML-KEM과 ML-DSA는 모두 격자(Lattice)에 기반한 암호 알고리즘으로, 각각 키 교환과 전자서명에 사용된다. SLH-DSA의 SLH는 Stateless Hash-Based를 의미한다. SLH-DSA는 해시 함수를 기반으로 전자서명을 한다.

2022년에 선정된 나머지 하나는 Falcon이라는 전자서명 알고리즘이다. 이 알고리즘은 FN-DSA(FIPS 206)라는 이름으로 별도의 표준화가 진행되고 있으며, NIST에서는 다양한 수학적 성질에 기반한 양자내성암호 알고리즘의 추가 표준화도 진행해 왔다. ([NIST의 2022년 선정 결과](https://www.nist.gov/news-events/news/2022/07/nist-announces-first-four-quantum-resistant-cryptographic-algorithms), [2024년 표준 발표](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved/), [NIST 표준화 현황](https://csrc.nist.gov/pqc-standardization))

2025년 3월에는 ML-KEM의 대안으로 오류정정부호에 기반한 키 캡슐화 알고리즘인 HQC를 추가로 선정하여 표준화를 추진하고 있다. ([NIST HQC 선정 발표](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption))

## TLS 1.3 표준의 개선

NIST에서 키 교환용 암호 알고리즘을 표준화하였으므로 이를 TLS 통신에 어떻게 적용할 것인지 살펴볼 필요가 있다.

TLS 1.3은 2018년에 [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html)으로 발표되었고, 2026년 7월에는 이를 대체하는 [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html)이 발표되었다.

TLS 1.3에서 바뀐 사항은 여러 가지가 있으나, PQC를 이해하기 위하여 우선 Cipher Suite의 구성부터 살펴보자. [1편에서 설명한 TLS 1.2 Cipher Suite]({{< ref "posts/tls-cryptography-1-overview#cipher-suites" >}})의 예를 보면 다음과 같다.

~~~text
TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
~~~

이 이름만으로 어떤 종류의 암호 알고리즘을 사용하는지 알 수 있다.

- ECDHE - 키 교환
- ECDSA - 전자서명을 이용한 상대방 인증
- AES_256_GCM - 통신 데이터 암호화 및 무결성 확인
- SHA384 - 키 유도에 사용되는 해시 함수

TLS 1.3에서는 Cipher Suite의 구성 방법이 다음과 같이 간소화되었다.

~~~text
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
~~~

이름에서 ECDHE, ECDSA에 해당하는 부분이 사라졌다. TLS 1.3의 Cipher Suite는 통신 데이터를 보호하는 대칭키 암호 방식(AEAD)과 키 유도 등에 사용되는 해시 함수를 정한다. 일반적인 인증서 기반 TLS 1.3 연결에서는 키 교환 방식과 전자서명 방식을 이와 별도의 항목으로 정한다.

| 협상 항목 | 주요 용도 | 예 |
| --- | --- | --- |
| Cipher Suite | 통신 데이터 보호와 키 유도에 사용하는 해시 | TLS_AES_256_GCM_SHA384 |
| Key Exchange Group (`supported_groups`, `key_share`) | 키 교환 방식과 해당 방식의 공개값 | X25519, X25519MLKEM768 |
| Signature Algorithm (`signature_algorithms`) | 상대방을 인증하기 위한 서명 방식 | ecdsa_secp256r1_sha256 |

이와 같이 구분되어 있어 새로운 키 교환 알고리즘을 TLS 1.3에 추가할 때 기존 AES 암호화 방식이나 서버 인증서까지 같이 변경할 필요가 없다. 실제로 양자내성암호를 적용하기 위한 TLS 1.3의 하이브리드(Hybrid) 키 교환 방식으로 2026년 8월에 [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)가 발표되었다.

예를 들어 `X25519MLKEM768`은 기존의 X25519(ECDHE 계열)와 양자내성암호인 ML-KEM-768을 함께 사용하여 공유 비밀을 얻는 방식이다. 두 알고리즘으로 각각 구한 공유 비밀을 결합하여 TLS의 키 유도에 사용한다. 이렇게 하면 두 알고리즘 중 하나에서 취약점이 발견되더라도 다른 하나가 안전한 한 키 교환의 안전성을 유지할 수 있도록 설계된 것이다. ([RFC 10024, §3 및 §4.3](https://www.rfc-editor.org/rfc/rfc10024.html#section-3))

클라이언트는 기존 ECDSA 인증서로 서버를 인증하면서도 이 새로운 방식으로 키 교환을 할 수 있다. 기존과 같이 `TLS_AES_256_GCM_SHA384`를 사용하여 통신 데이터를 보호하면 된다. 이 단계에서는 키 교환에 양자내성암호를 적용한 것이므로 상대방 인증에 사용되는 전자서명도 향후 양자내성암호로 전환할 필요가 있다. ML-DSA 자체는 이미 NIST 표준으로 발표되었으며, 이 글을 쓰는 시점(2026년 12월 4일)에는 TLS 1.3에서 ML-DSA를 사용하는 표준 문서도 RFC 발행을 기다리고 있다. ([IETF - Use of ML-DSA in TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/))

## 정리

양자컴퓨팅과 암호 분석 기술의 발전에 대응하기 위하여 RSA와 ECC를 계속 사용하는 동안에는 권고에 맞추어 키 길이를 늘리고, 동시에 양자내성암호(PQC)로의 전환을 서둘러 진행할 필요가 있다.

TLS에서 사용하는 암호 알고리즘 중에는 과거에 암호화된 통신 데이터의 해독에도 영향을 주는 키 교환 방식이 우선적인 대응 대상이다. NIST에서는 키 교환에 사용되는 ML-KEM과 전자서명에 사용되는 ML-DSA를 각각 표준화하였다. TLS 1.3에서는 키 교환 방식과 전자서명 방식이 구분되어 있으므로 기존 인증서를 사용하면서 ML-KEM 기반의 하이브리드 키 교환 방식부터 적용해 볼 수 있다.

[다음 글]({{< ref "posts/tls-cryptography-16-lattice" >}})에서는 작은 수의 예로 ML-KEM과 ML-DSA의 기본 원리를 알아보고, [그다음 글]({{< ref "posts/tls-cryptography-17-ml-kem" >}})에서 실제 ML-KEM의 구성을 OpenSSL로 확인해 보기로 한다.
