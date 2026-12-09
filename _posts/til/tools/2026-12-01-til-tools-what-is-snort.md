---
title: "[Snort] Snort와 Snort Rule Signature란?"
description: Snort와 Rule Signature에 대하여
author: bin
date: 2026-12-01 09:00:00 +0800
categories: [TIL, Tools]
tags: [Tools, Snort, Snort Rule]
pin: false
math: true
mermaid: true
image:
 path: https://miro.medium.com/1*3LH_UXJZzVHYRCT18gjA1Q.png
 alt: Today I Learnd
---
_Snort[^1]_
{: .text-center }

<br>

## Snort란?
---
Snort 는 1998년 Martin Roesch에 의해 개발된 오픈 소스 기반 IDPS (Intrusion Detection Prevention System)으로 시그니처 기반 탐지 시스템으로서 사전에 정의한 규칙(Rule)과 매칭이 될 경우 탐지되는 방식을 사용하는 시스템이다.

일반적으로 네트워크에 구성 시 침입탐지시스템(NIDS, Network-based Intrusion Detection System)으로 동작하며. 인라인(Inline) 모드로 구성하면 탐지한 패킷을 차단하는 침입방지시스템(IPS, Intrusion Prevention System)으로도 동작한다.

현재까지도 침입 탐지 시스템 (IDS) 중 가장 널리 사용되고 있는 오픈소스 시스템이다.

<br>
<br>
<br>
<br>
<br>

## Snort 기능
---
- **Sniffer**
	- 네트워크 인터페이스를 통해 들어오는 패킷을 단순히 캡처하여 화면에 출력한다.
	
- **Packet Logger**
	- 네트워크 인터페이스를 통해 들어오는 패킷을 파일에 기록한다.
	
- **IDS / IPS**
	- Snort의 가장 강력한 모드로, 네트워크 트래픽을 실시간으로 분석하고, 정의된 규칙에 따라 침입 시도를 탐지한다. 탐지된 이벤트는 로그 파일에 기록되거나 알림으로 전송될 수 있다.

<br>
<br>
<br>
<br>
<br>

## Snort의 구성
---
![snort 동작 순서](https://yesxyz.kr/wp-content/uploads/2024/03/itbase_20240326_01-2.png)
_Snort 동작 순서[^2]_
{: .text-center }

<br>

1. **Sniffer**
	- 네트워크 인터페이스를 Promiscuous Mode로 동작
	- 네트워크 인터페이스에서 패킷을 수집한다
	
2. **Preprocessor**
	- Sniffer로 부터 받은 패킷을 특정 플러그인으로 검사
	- 단편화 재조합, TCP 스트림 재조립, 프로토콜 정규화 등 탐지 전 가공을 수행한다
	
3. **Detection Engine**
	- Rule 기반의 패킷 검색 수행
	- 패킷이 일치할 경우 Alert/Logging 으로 전달
	
4. Alert/Logging
	- 로그 파일 (/var/log/snort), 네트워크, SMB SNMP 등으로 전달
	- Snort Rule 매칭 결과에 따라 경고나 로그등 출력한다

<br>
<br>
<br>
<br>
<br>

## Rule Signature
---
![Rule Signature](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FbwfeHI%2FbtsQI8lx6rc%2FAAAAAAAAAAAAAAAAAAAAANzut-U49Tbr9dgNkmGJpfRsTL3vYYJLLsKSXOmia2W0%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1798729199%26allow_ip%3D%26allow_referer%3D%26signature%3DJb4oWh5jIaqjQJzHDml%252FxhuheTA%253D)
_Rule Signature[^3]_
{: .text-center }

<br>

Snort의 Rule Signature는 **룰 헤더(Rule Header)**와 **룰 옵션(Rule Option)** 두 부분으로 구성된다.

<br>

- **Rule Header (Rule Tree Node)**
	- 처리 방식(Action), 프로토콜, 출발지 IP와 포트, 방향 연산자, 목적지 IP와 포트를 적용
	
- **Rule Option (Option Tree Node)**
	- 괄호 안에 기술하며, 각 옵션은 세미콜론(;)으로 구분하고 옵션명과 값은 콜론(:)으로 구분한다.

<br>
<br>

### Rule Header (Rule Tree Node)
---
#### Action
---
탐지 시 수행할 동작을 지정

<br>

- `alert`
	- 로그를 남기고 경고를 발생시킨다.
	
- `log`
	- 해당 패킷을 기록한다.
	
- `pass`
	- 해당 패킷을 무시한다.

**인라인**
- `reject`
	- 패킷을 차단하고 기록 후 TCP는 RST, UDP는 ICMP Port Unreachable 전송
	
- `drop`
	- 상대방에게 응답하지 않고 패킷을 차단하고 기록한다.
	
- `sdrop`
	- 기록을 남기지 않고 패킷을 차단한다.

<br>
<br>

#### Protocol
---
탐지 할 프로토콜의 종류를 정의

<br>

- `tcp`
	- TCP 탐지
	
- `udp`
	- UDP 탐지
	
- `icmp`
	- ICMP 메시지 탐지
	
- `ip`
	- IP 전체 탐지
	
- `any`
	- 전체 탐지

<br>
<br>

#### Source / Destination IP
---
패킷을 보내는 출발지 / 목적지 IP 주소를 지정

<br>

- `any`
	- 모든 IP 주소
	
- `192.168.0.0`
	- 특정 IP 주소
	
- `192.168.0.0/24`
	- CIDR 표기 대역
	
- `!192.168.0.0/24`
	- 해당 대역/IP 주소를 제외한 나머지 (부정 연산자)
	
- `$HOME_NET, $EXTERNAL_NET 등`
	- snort.conf에 정의한 변수
	
- `[192.168.0.0/24, 10.0.0.0/8]`
	- 여러 IP 대역 리스트 

<br>
<br>

####  Source / Destination Port
---
패킷을 보내는 출발지 / 목적지 포트 번호를 지정

<br>

- `any`
	- 모든 Port 주소
	
- `1:1024`
	- 1번부터 1024번 Port까지
	
- `!1024`
	- 해당 Port를 제외한 나머지 (부정 연산자)
	
- `:1024`
	- 1024번 이하 Port
	
- `1024:`
	- 1024번 이상 Port
	
- `$HTTP_PORTS 등`
	- `snort.conf`에 정의한 변수
	
- `[1:1024, 4444, 5555]`
	- 여러 Port 리스트 

<br>
<br>

#### Direction
---
방향 연산자는 규칙이 적용되어야 하는 트래픽의 방향을 나타냄

<br>

- `->`
	- 단방향, 왼쪽에는 Source 정보를 오른쪽에는 Destination 정보를 작성
	
- `<>`
	- 양방향, 송신자와 수신자를 구분하지 않고 모두 탐지

<br>
<br>

### Rule Option (Option Tree Node)
---
#### General Rule Options
---
General은 패킷의 내용을 검사하는 조건이라기보다, 탐지 규칙에 대한 설명과 식별 정보를 지정하는 옵션이다.

<br>

- `msg`
	- 규칙이 일치했을 때 출력할 경고 메시지
	
- `reference`
	- CVE, URL 등 외부 취약점·공격 정보 참조
	
- `gid`
	- 규칙을 생성한 Snort Generator의 식별 번호
	
- `sid`
	- 개별 Snort Rule의 고유 식별 번호
	
- `rev`
	- Rule의 수정 및 개정 번호
	
- `classtype`
	- 탐지 이벤트의 공격 유형 분류
	
- `priority`
	- 이벤트의 심각도 및 우선순위 지정
	
- `metadata`
	- 규칙에 추가적인 메타데이터 기록
	
- `service`
	- 규칙이 적용될 애플리케이션 서비스 지정
	
- `rem`
	- 규칙에 임의의 주석 또는 설명 추가
	
- `file_meta`
	- 파일 식별 규칙에 사용할 파일 메타데이터 지정

<br>
<br>

#### Payload Detection Rule Options
---
Payload는 패킷의 데이터 영역을 검사한다. 예를 들어 HTTP 요청에 포함된 SQL Injection 문자열, 악성 명령어, 파일 내용 등을 탐지할 때 사용함

<br>

##### Content 검사 및 검색 위치 지정
---
- `content`
	- 문자열 또는 16진수 패턴 검색
	
- `fast_pattern`
	- 해당 Content를 패턴 검색의 우선 기준으로 사용해 탐지 성능 최적화
	
- `nocase`
	- 대소문자를 구분하지 않고 검색
	
- `width`
	- Content 문자 하나를 표현할 비트 폭 지정
	
- `endian`
	- 다중 바이트 Content 검색 시 바이트 순서 지정
	
- `offset`
	- 버퍼 시작점으로부터 검색을 시작할 위치 지정
	
- `depth`
	- 버퍼 시작점으로부터 검색할 최대 범위 지정
	
- `distance`
	- 직전 Content가 발견된 위치를 기준으로 검색 시작점 지정
	
- `within`
	- 직전 Content가 발견된 위치를 기준으로 검색할 최대 범위 지정

<br>
<br>

##### Payload 버퍼 선택
---
- `pkt_data`
	 - 기본 패킷 데이터 버퍼를 검사하도록 설정
	
- `raw_data`
	- 정규화되지 않은 원본 패킷 데이터를 검사
	
- `file_data`
	- 파일 추출·검사 과정에서 제공되는 파일 데이터 버퍼 선택
	
- `js_data`
	- JavaScript 데이터 버퍼 선택
	
- `vba_data`
	- VBA 매크로 데이터 버퍼 선택

<br>
<br>

##### Payload 길이 및 데이터 존재 여부 검사
---
- `bufferlen`
	- 현재 검사 버퍼의 길이를 조건으로 검사
	
- `isdataat`
	- 지정된 위치에 데이터가 존재하는지 확인
	
- `dsize`
	- 패킷 Payload의 크기를 조건으로 검사

<br>
<br>

##### 정규표현식 및 패턴 검사
---
- `pcre`
	- PCRE 정규표현식으로 패킷 데이터 검사
	
- `regex`
	- 정규표현식 기반 패턴 검사

<br>
<br>

##### 숫자 및 바이트 단위 검사
---
- `byte_extract`
	- 지정 위치의 바이트를 읽어 변수에 저장
	
- `byte_test`
	- 지정 위치의 바이트 값을 특정 조건과 비교
	
- `byte_math`
	- 읽어온 바이트 값으로 수학 연산 수행
	
- `byte_jump`
	- 바이트 값을 읽고 그 값에 따라 검사 위치 이동
	
- `ber_data`
	- BER 인코딩 데이터의 검사 영역 설정
	
- `ber_skip`
	- BER 인코딩 데이터에서 지정한 부분 건너뛰기

<br>
<br>

##### Base64 및 해시 검사
---
- `base64_decode`
	- Base64로 인코딩된 데이터를 디코딩
	
- `base64_data`
	- 디코딩된 Base64 데이터를 검사 버퍼로 선택
	
- `md5`
	- 데이터의 MD5 해시 검사
	
- `sha256`
	- 데이터의 SHA-256 해시 검사
	
- `sha512`
	- 데이터의 SHA-512 해시 검사

<br>
<br>

##### TLS 관련 Payload
---
- `ssl_state`
	- TLS/SSL 연결의 상태를 조건으로 검사
	
- `ssl_version`
	- TLS/SSL 프로토콜 버전을 조건으로 검사

<br>
<br>

#### HTTP Specific Options
---
사실 HTTP는 General, Payload와 같은 최상위 분류가 아니라 Payload Detection에 속하는 세부 옵션 그룹으로 HTTP Inspector가 HTTP 요청과 응답을 분석하고, URI, Header, Cookie, Body 등의 영역을 별도 버퍼로 분리한다. 이를 통해 특정 영역만 선택하여 검사할 수 있다.

<br>

##### HTTP Sticky Buffer
---
- `http_uri`
    - 정규화된 URI 검사
    
- `http_raw_uri`
    - 정규화되지 않은 원본 URI 검사
    
- `http_decoded_uri`
    - 경로 단순화 처리를 하지 않은 디코딩 URI 검사
    
- `http_header`
    - 정규화된 HTTP Header 검사
    
- `http_raw_header`
    - 원본 HTTP Header 검사
    
- `http_cookie`
    - 정규화된 Cookie 검사
    
- `http_raw_cookie`
    - 원본 Cookie 검사
    
- `http_client_body`
    - 정규화된 HTTP 요청 Body 검사
    
- `http_raw_body`
    - 정규화되지 않은 HTTP 요청 Body 및 응답 데이터 검사
    
- `http_param`
    - 지정한 HTTP 파라미터 값 검사
    
- `http_method`
    - GET, POST, PUT 등 HTTP Method 검사
    
- `http_version`
    - HTTP 요청 및 응답 버전 검사
    
- `http_stat_code`
    - HTTP 응답 상태 코드 검사
    
- `http_stat_msg`
    - HTTP 응답 상태 메시지 검사
    
- `http_raw_request`
    - 정규화되지 않은 HTTP 요청 시작 행 검사
    
- `http_raw_status`
    - 정규화되지 않은 HTTP 상태 행 검사
    
- `http_trailer`
    - 정규화된 HTTP Trailer 검사
    
- `http_raw_trailer`
    - 정규화되지 않은 HTTP Trailer 검사

<br>
<br>

##### HTTP Non-Sticky Options
---
- `http_true_ip`
    - 프록시 관련 요청 헤더 등에 저장된 원본 클라이언트 IP 검사
    
- `http_version_match`
    - HTTP 메시지의 버전이 지정된 버전 목록과 일치하는지 검사
    
- `http_max_header_line`
    - HTTP 요청 또는 응답에서 가장 긴 Header 행의 길이 검사
    
- `http_max_trailer_line`
    - HTTP 요청 또는 응답에서 가장 긴 Trailer 행의 길이 검사
    
- `http_num_headers`
    - HTTP Header의 개수 검사
    
- `http_num_trailers`
    - HTTP Trailer의 개수 검사
    
- `http_num_cookies`
    - HTTP Cookie의 개수 검사
    
- `http_header_test`
    - 특정 HTTP Header 필드에 대해 존재 여부, 개수, 길이 등의 조건 검사
    
- `http_trailer_test`
    - 특정 HTTP Trailer 필드에 대한 조건 검사

<br>
<br>

##### HTTP/2 Specific Options
---
- `http2_frame_header`
    - HTTP/2 프레임의 9바이트 Frame Header 검사
    
- `http2_frame_data`
    - HTTP/2 프레임의 데이터 영역 검사

<br>
<br>

#### Non-Payload Detection Rule Options
---
패킷의 데이터 영역이 아닌 헤더 정보와 네트워크 세션 상태 등을 검사

<br>

##### IP Header Options
---
- `fragoffset`
    - IP Fragment Offset 값 검사
    
- `ttl`
    - IP 패킷의 TTL(Time To Live) 값 검사
    
- `tos`
    - IP 패킷의 ToS(Type of Service) 필드 검사
    
- `id`
    - IP Identification 필드 검사
    
- `ipopts`
    - IP Header에 포함된 특정 IP Option 검사
    
- `fragbits`
    - IP Header의 Fragmentation 및 예약 비트 검사
    
- `ip_proto`
    - IP Header의 Protocol 필드 검사

<br>
<br>

##### TCP Header Options
---
- `flags`
    - TCP Flag 검사
    
- `seq`
    - TCP Sequence Number 검사
    
- `ack`
    - TCP Acknowledgment Number 검사
    
- `window`
    - TCP Window Size 검사
    
- `flow`
    - 현재 패킷의 세션 방향 및 연결 상태 검사
    
- `flowbits`
    - 세션별 사용자 정의 상태 플래그 설정 및 검사
    
- `stream_reassemble`
    - TCP Stream 재조립 활성화 또는 비활성화
    
- `stream_size`
    - TCP Stream의 데이터 크기 검사

<br>
<br>

##### Flow Options
---
**Flow 조건**
- `to_server`
    - 클라이언트에서 서버로 전송되는 패킷
    
- `to_client`
    - 서버에서 클라이언트로 전송되는 패킷
    
- `from_client`
    - 클라이언트 방향에서 발생한 패킷
    
- `from_server`
    - 서버 방향에서 발생한 패킷
    
- `established`
    - 연결이 성립된 상태
    
- `not_established`
    - 연결이 성립되지 않은 상태
    
- `stateless`
    - 세션 상태와 관계없이 검사
    
- `no_stream`
    - Stream 재조립을 거치지 않은 패킷
    
- `only_stream`
    - Stream 재조립을 거친 패킷

<br>
<br>

**Flowbits 조건**
- `set`
	- Flowbit 설정
	
- `unset`
	- Flowbit 제거
	
- `isset`
	- Flowbit이 설정되어 있는지 검사
	
- `isnotset`
	- Flowbit이 설정되어 있지 않은지 검사
	
- `toggle`
	- Flowbit 상태 반전
	
- `noalert`
	- Flowbit 관련 Rule에서 Alert 발생 억제

<br>
<br>

##### ICMP Options
---
- `itype`
    - ICMP Type 필드 검사
    
- `icode`
    - ICMP Code 필드 검사
    
- `icmp_id`
    - ICMP Identifier 필드 검사
    
- `icmp_seq`
    - ICMP Sequence Number 필드 검사

<br>
<br>

##### Other Non-Payload Options
---
- `rpc`
    - SUNRPC 요청의 특정 프로그램, 버전, 프로시저 등 검사
    
- `file_type`
    - 특정 파일 형식이나 파일 형식 버전에 제한하여 검사

<br>
<br>

#### Post-Detection Rule Options
---
탐지 조건이 충족된 이후 수행하는 동작을 지정

<br>

- `detection_filter`
	- 지정된 시간 동안 특정 횟수 이상 규칙이 일치해야 이벤트 발생
	
- `replace`
	- 일치한 Payload 데이터를 다른 데이터로 교체
	
- `tag`
	- 규칙이 발생한 이후 추가 패킷을 기록

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Reference
---
- [Snort - 03. Snort Rule 구조](https://net123.tistory.com/579)
- [Snort / Snort Rule Signature ( Snort 개요 / Snort 기능 / Snort Rule )](https://maker5587.tistory.com/24)
- [[네트워크] Snort와 Suricata에 대하여, 그리고 Snort Rule 필수 사용법](https://yesxyz.kr/comparison-with-snort-and-suricata/)
- [Snort 룰(Rule) 작성법 총정리: 룰 헤더·옵션 구조와 탐지 규칙 예제 (정보보안기사 실기)](https://securitymax.tistory.com/172)
- [Snort란?](https://hjmzmfla.tistory.com/17)
- [스노트(Snort) 시작하기](https://rybbit-life-debugging.tistory.com/34)

<br>

[^1]: 출처: https://medium.com/@acaremrullahkku/what-is-snort-547916bece5f
[^2]: 출처: https://yesxyz.kr/comparison-with-snort-and-suricata/
[^3]: 출처: https://rybbit-life-debugging.tistory.com/34
