---
title: "TLS/암호 알고리즘 쉽게 이해하기(18) - TLS 1.3 하이브리드 키교환"
date: "2026-12-08T08:00:00+09:00"
lastmod: "2026-12-08T08:00:00+09:00"
draft: false
authors: ["YSLee"]
tags: ["Cryptography", "TLS", "PQC", "ML-KEM", "OpenSSL"]
categories: ["Security"]
series: ["TLS/암호 알고리즘 쉽게 이해하기"]
---

이전 글에서는 [ML-KEM]({{< ref "posts/tls-cryptography-17-ml-kem" >}})을 이용하여 Alice와 Bob이 같은 공유 비밀을 얻는 것을 확인하였다. 이번에는 TLS 1.3 연결에서 X25519와 함께 사용해 본다. 서버 인증서는 하나만 만들고 키교환 방식을 바꾸어 보면, 출력의 어느 부분이 달라지는지 쉽게 알 수 있다.

## X25519와 ML-KEM을 같이 사용하기

[X25519]({{< ref "posts/tls-cryptography-12-ecc2" >}})를 쓸 때는 클라이언트와 서버가 각자의 X25519 공개값을 전달한다. ML-KEM에서는 한쪽이 공개키를 보내고 상대가 캡슐을 돌려준다. TLS 1.3의 `X25519MLKEM768` 그룹은 이 둘을 같은 핸드셰이크에 넣는다.

17편의 Alice를 TLS 클라이언트, Bob을 TLS 서버라고 놓으면 어느 쪽이 ML-KEM 공개키를 보내는지 기억하기 쉽다. 클라이언트가 먼저 Alice처럼 키 쌍을 만들고 공개키를 보낸다. 서버는 Bob처럼 받은 공개키로 캡슐화하여 공유 비밀 하나를 먼저 얻는다. 캡슐이 서버의 응답에 들어 있으므로, 클라이언트는 그 응답을 받으면 자기 개인키로 같은 비밀을 얻을 수 있다.

이와 나란히 X25519도 계산한다. X25519에서는 클라이언트와 서버가 각각 자신의 개인키와 상대의 공개값을 사용한다. 한 연결의 양쪽에서 계산이 끝나면 각자 같은 결과 두 개를 가지고 있는 셈이다. 하나는 ML-KEM에서, 다른 하나는 X25519에서 나온다.

{{< mermaid >}}sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: X25519 키 쌍과 ML-KEM 키 쌍 생성
    C->>S: ClientHello (ML-KEM 공개키 + X25519 공개값)
    Note over S: ML-KEM 캡슐화, X25519 공유 비밀 계산
    S->>C: ServerHello (ML-KEM 캡슐 + X25519 공개값)
    Note over C: ML-KEM 역캡슐화, X25519 공유 비밀 계산
    Note over C,S: 두 비밀을 조합해 핸드셰이크 키 유도
    S->>C: Certificate, CertificateVerify, Finished
    C->>S: Finished
{{< /mermaid >}}

메시지를 하나씩 보면, 클라이언트가 보내는 키 공유 값의 길이는 ML-KEM-768 공개키 $1,184$바이트와 X25519 공개값 $32$바이트를 합한 $1,216$바이트다. 서버 쪽은 ML-KEM 캡슐 $1,088$바이트와 X25519 공개값 $32$바이트를 합한 $1,120$바이트다. 이것은 각 Hello 안에 들어 있는 **키 공유 값**의 길이다.

계산이 끝나면 양쪽에서 ML-KEM 공유 비밀과 X25519 공유 비밀을 각각 $32$바이트씩 얻는다. 이 그룹에서는 ML-KEM 결과를 먼저 두고 그 뒤에 X25519 결과를 붙인 $64$바이트가 TLS 키 유도 과정의 입력이 된다. 일반 데이터와 인증 메시지에 사용할 키는 TLS의 키 유도 과정에서 나온다. [RFC 10024 §4](https://www.rfc-editor.org/rfc/rfc10024.html#section-4) · [RFC 9846 §7.1](https://www.rfc-editor.org/rfc/rfc9846.html#section-7.1)

그림에서 전송된 것과 각자 계산한 것을 구분해 보자. Hello 메시지에 들어 있는 것은 공개값과 캡슐이다. $64$바이트는 이 값을 받고 나서 각자 계산하는 결과다. 양쪽이 같은 순서로 두 결과를 이어 붙여 TLS의 키 유도에 넣기 때문에, 서로 보낼 필요 없이 같은 방법으로 연결에 필요한 키들을 구할 수 있다. 이렇게 만들어진 핸드셰이크 키로 서버 인증서와 `CertificateVerify` 등이 들어 있는 후속 메시지를 보호한다.

서버 인증서에 들어 있는 공개키의 용도도 여기에서 다시 볼 수 있다. 그림 맨 위에서 클라이언트가 만들어 보낸 ML-KEM 공개키는 이번 연결의 키교환에 쓰인다. 아래에서 서버가 보낸 인증서의 ECDSA 공개키는 서버의 서명을 검증하는 데 쓰인다. 같은 연결에 공개키가 여러 종류 등장할 수 있는 이유다.

두 방식을 같이 사용하는 목적은 키교환의 보안을 한 방식에만 의존하지 않도록 하는 것이다. 이 조합은 TLS 핸드셰이크와 함께 설계되었다. 구현할 때는 TLS 라이브러리에서 제공하는 그룹 하나를 설정하면 된다.

### 지원 목록과 실제로 보낸 값

클라이언트가 여러 그룹을 알고 있다면 어떤 그룹을 지원하는지 목록을 알릴 수 있다. TLS에서는 이를 `supported_groups`라고 한다. 그중 먼저 사용될 것 같은 그룹은 공개값까지 만들어 `key_share`에 넣을 수 있다. 그룹 이름을 알려주는 것과, 그 그룹으로 계산을 바로 시작할 수 있도록 공개값을 같이 보내는 것은 이렇게 구별한다.

예를 들어 클라이언트의 목록에는 하이브리드와 X25519가 모두 있지만, 첫 메시지에 하이브리드의 공개값만 넣었다고 하자. 서버가 X25519를 선택하면 클라이언트가 X25519 공개값을 한 번 더 보내야 할 수 있다. 이 요청을 `HelloRetryRequest`라고 한다. 최종 연결은 TLS 1.3/X25519가 될 수 있고, 요청을 오간 시간은 측정에 추가된다. [RFC 9846 §4.2.4와 §4.3.8](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.2.4)

## OpenSSL로 동작 확인

OpenSSL 3.5.9에서 `s_server`로 서버를 하나 띄우고, `s_client`에서 TLS 버전과 그룹을 바꾸어 접속해 본다. 실습에서 만든 인증서는 명시적으로 신뢰하게 하고, 이름도 확인한다.

여기서는 두 터미널이 하는 일이 다르다. A에서는 서버를 한 번 켜 놓는다. B에서는 클라이언트 명령을 여러 번 실행한다. 접속할 때마다 연결은 새로 시작하지만 A의 인증서와 개인키 파일은 계속 같은 것을 사용한다. 따라서 결과를 비교할 때 인증서를 새로 만들어서 생긴 차이를 제거할 수 있다. 포트는 양쪽 모두 `8443`을 사용한다.

### 터미널 A에서 서버 시작

~~~sh
# 사용할 openssl 명령과 버전 확인
OPENSSL=openssl
"$OPENSSL" version

# 시험용 디렉토리를 만들고 이동한다.
# umask 077: 새로 만드는 파일과 디렉토리는 자신만 접근할 수 있다.
umask 077
PQC_TLS_LAB="$(mktemp -d)"
cd "$PQC_TLS_LAB"
printf 'lab directory: %s\n' "$PQC_TLS_LAB"

# 서버 인증에 사용할 P-256 ECDSA 개인키 생성
"$OPENSSL" genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 \
  -out localhost.key

# localhost 이름의 자체 서명 인증서 생성 (유효 기간 2일)
"$OPENSSL" req -x509 -new -key localhost.key -sha256 -days 2 \
  -subj '/CN=localhost' -addext 'subjectAltName=DNS:localhost' \
  -out localhost.crt

# 생성한 개인키와 인증서를 text로 출력
"$OPENSSL" pkey -in localhost.key -text -noout
"$OPENSSL" x509 -in localhost.crt -text -noout

# 127.0.0.1:8443에서 서버 시작
# - TLS 1.2와 TLS 1.3을 모두 허용
# - -groups: 서버가 지원하는 키교환 그룹
# - -cipher: TLS 1.2 연결에서 사용할 암호 스위트
"$OPENSSL" s_server -accept 127.0.0.1:8443 -www \
  -cert localhost.crt -key localhost.key \
  -min_protocol TLSv1.2 -max_protocol TLSv1.3 \
  -groups X25519MLKEM768:X25519:P-256 \
  -cipher ECDHE-ECDSA-AES256-GCM-SHA384
~~~

터미널 A가 출력한 디렉토리는 다음 터미널에서도 사용한다. `-groups`의 P-256은 아래의 TLS 1.2 ECDSA 인증 시험에 사용한 인증서 곡선이다.

개인키와 인증서를 text로 출력한 결과에서 주요 부분만 뽑으면 다음과 같다. 키 값과 날짜는 실행할 때마다 다르다.

~~~text
Private-Key: (256 bit)
priv:
    c6:f7:5b:13:0e:3e:71:17:96:b7:7f:23:dd:06:8f:
    ...
pub:
    04:02:23:c7:c0:b2:f2:1b:5c:44:d6:9b:e9:6d:69:
    ...
ASN1 OID: prime256v1
NIST CURVE: P-256

Certificate:
    Data:
        ...
        Signature Algorithm: ecdsa-with-SHA256
        Issuer: CN=localhost
        Validity
            Not Before: Dec  9 04:21:35 2026 GMT
            Not After : Dec 11 04:21:35 2026 GMT
        Subject: CN=localhost
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:02:23:c7:c0:b2:f2:1b:5c:44:d6:9b:e9:6d:69:
                    ...
                NIST CURVE: P-256
        X509v3 extensions:
            ...
            X509v3 Subject Alternative Name:
                DNS:localhost
    Signature Algorithm: ecdsa-with-SHA256
~~~

- 개인키 출력의 `priv`는 32바이트 비밀 값이고, `pub`는 `04` 뒤에 P-256 곡선 위 점의 x, y 좌표를 32바이트씩 붙인 65바이트 공개키이다.
- 인증서의 `Subject Public Key Info`에는 개인키 출력과 같은 `pub` 값이 들어 있다.
- `Issuer`와 `Subject`가 모두 `CN=localhost`이므로 자기 개인키로 서명한 자체 서명 인증서이다. 서명 방식은 `ecdsa-with-SHA256`이다.
- `Subject Alternative Name`의 `DNS:localhost`는 터미널 B에서 `-verify_hostname localhost`로 확인하는 이름이다.

이 개인키와 인증서는 서버 인증에만 사용한다. 아래에서 키교환 그룹을 바꾸어 접속해도 같은 파일을 그대로 사용한다.

### 터미널 B에서 그룹을 바꾸며 연결

~~~sh
# 터미널 A가 출력한 디렉토리로 이동
cd '/path/from/terminal-A'
OPENSSL=openssl

# 서버에 접속하여 협상 결과를 요약하여 출력하는 함수
# - localhost.crt를 신뢰하는 인증서로, localhost를 서버 이름으로 검증
# - 검증에 실패하면 연결을 중단
# - </dev/null: 핸드셰이크가 끝나면 바로 종료
probe_tls() {
  "$OPENSSL" s_client -connect 127.0.0.1:8443 \
    -servername localhost -verify_hostname localhost \
    -verify_return_error -CAfile localhost.crt -brief "$@" </dev/null
}

# 1. TLS 1.2, X25519 또는 P-256 ECDHE 키교환
probe_tls -tls1_2 -groups X25519:P-256 \
  -cipher ECDHE-ECDSA-AES256-GCM-SHA384
# 2. TLS 1.3, X25519 키교환
probe_tls -tls1_3 -groups X25519 \
  -ciphersuites TLS_AES_256_GCM_SHA384
# 3. TLS 1.3, X25519MLKEM768 하이브리드 키교환
probe_tls -tls1_3 -groups X25519MLKEM768 \
  -ciphersuites TLS_AES_256_GCM_SHA384
~~~

OpenSSL 3.5.9의 출력에서 비교할 부분만 뽑으면 다음과 같다.

~~~text
Protocol version: TLSv1.2
Ciphersuite: ECDHE-ECDSA-AES256-GCM-SHA384
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Peer Temp Key: X25519, 253 bits

Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Peer Temp Key: X25519, 253 bits

Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
~~~

먼저 1번과 2번을 비교해 보면 인증 방식은 같은데 TLS 1.3에서는 암호 스위트 이름에 키교환과 서명 이름이 빠졌음을 볼 수 있다. 명령에서도 TLS 1.2는 `-cipher`를 사용하고, TLS 1.3은 `-ciphersuites`를 사용하였다.

2번과 3번을 비교하면 TLS 버전, 암호 스위트와 인증서는 같다. 3번에서 협상된 그룹이 `X25519MLKEM768`로 바뀌었다. 도구에 알고리즘이 설치돼 있는지 확인하는 것과, 실제 연결에서 그 그룹을 선택했는지 확인하는 것은 이렇게 구분할 수 있다.

출력을 한 줄씩 보면 다음과 같이 정리할 수 있다.

- `Protocol version`은 연결 전체의 버전이다. `TLSv1.3`이 같아도 키교환 그룹에는 여러 선택이 있다.
- `Signature type`은 이 연결을 인증할 때 서버가 실제로 사용한 서명 방식이다. 세 번 모두 `ecdsa_secp256r1_sha256`인 것을 확인할 수 있다.
- `Verification: OK`는 이 실험에서 설정한 신뢰 인증서와 이름으로 상대 검증을 통과했다는 의미다. 별도의 테스트용 인증서를 직접 신뢰하도록 설정했기 때문에 로컬에서 시험할 수 있다.
- 마지막 그룹 관련 줄을 보면 원하는 키교환이 선택되었는지 알 수 있다. 이 버전의 OpenSSL은 X25519를 `Peer Temp Key`에, 하이브리드 그룹을 `Negotiated TLS1.3 group`에 표시했다.

예를 들어 3번 결과에서 `Ciphersuite`가 바뀌지 않았다는 이유로 설정이 적용되지 않았다고 판단하면 놓치는 부분이 생긴다. 바꾼 것은 그룹 설정이므로 그룹 이름에서 확인한다.

## Hello 메시지 크기 확인

같은 연결에 `-msg`를 추가하면 OpenSSL이 핸드셰이크 메시지와 길이를 표시한다. 터미널 B에서 계속 실행한다.

~~~sh
# 두 그룹으로 차례로 접속하여 ClientHello와 ServerHello의 길이만 출력
for group in X25519 X25519MLKEM768; do
  printf '%s\n' "$group"
  probe_tls -tls1_3 -groups "$group" \
    -ciphersuites TLS_AES_256_GCM_SHA384 -msg 2>&1 |
    awk '/Handshake \[length [0-9a-f]+\], (ClientHello|ServerHello)$/'
done
~~~

~~~text
X25519
>>> TLS 1.3, Handshake [length 00e2], ClientHello
<<< TLS 1.3, Handshake [length 007a], ServerHello
X25519MLKEM768
>>> TLS 1.3, Handshake [length 057a], ClientHello
<<< TLS 1.3, Handshake [length 04ba], ServerHello
~~~

`-msg`의 길이는 16진수다. 위 결과를 10진수로 보면 ClientHello는 $226$에서 $1,402$바이트로, ServerHello는 $122$에서 $1,210$바이트로 늘었다. 여기에서 보는 것은 핸드셰이크 메시지 하나의 길이다. 실제 TCP로 보낸 바이트나 패킷 수를 비교하려면 레코드와 TCP 헤더, 분할·재전송도 함께 보아야 한다. 이 부분은 21편의 임베디드 제품 시험에서 다시 살펴본다.

실제로 서버가 보낸 두 Hello 길이의 차이는 $1,210-122=1,088$바이트다. 17편에서 만든 ML-KEM-768 캡슐과 같은 길이다. 클라이언트 쪽에서는 $1,402-226=1,176$바이트가 늘었다. 앞에서 계산한 $1,216$바이트는 하이브리드 그룹의 공개값 묶음 하나의 크기이고, 이 숫자들은 OpenSSL이 두 번에 걸쳐 실제로 만든 메시지 길이를 비교한 값이다. 공개값이 차지하는 바이트와 메시지 전체를 따로 기록해 두면 제품에서 패킷을 볼 때도 혼동이 줄어든다.

## 정리

같은 ECDSA 인증서로 기존 키교환과 하이브리드 키교환을 모두 시험해 보았다. 위 실습에서 두 TLS 1.3 연결은 서버 인증과 데이터 보호에 같은 방식을 쓰고, 키교환만 다르다. [다음 글]({{< ref "posts/tls-cryptography-19-ml-dsa" >}})에서는 인증에 쓰는 서명을 ML-DSA로 바꾸어 시험해 본다.
