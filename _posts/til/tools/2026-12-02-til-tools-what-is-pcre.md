---
title: "[PCRE] PCRE와 주요 기능의 이해"
description: 정규표현식(Regex)의 구현체인 PCRE(Perl Compatible Regular Expressions)의 특징과 문법에 대하여
author: bin
date: 2026-12-02 09:00:00 +0800
categories: [TIL, Tools]
tags: [Tools, Regex, PCRE, Snort, Snort Rule]
pin: false
math: true
mermaid: true
image:
 path: https://external-preview.redd.it/regex-powerful-and-readable-regexes-rivaling-pcre-perl-in-a-v0-d6LRoatfUYYbCfDMSAuIo9sxijWnpONSa0k_Dd1Nc84.png?width=640&crop=smart&auto=webp&s=99324365e725df90722bcd2f7a89e9ad0e30ea26
 alt: Today I Learnd
---
_PCRE[^1]_
{: .text-center }

<br>

## PCRE란?
---
PCRE는 **Perl Compatible Regular Expressions**의 약자로, Perl의 정규표현식 문법과 동작을 최대한 비슷하게 구현한 C 라이브러리이다. 1997년 **필립 하젤(Philip Hazel)**이 Exim 메일 서버를 위해 만들기 시작한것으로 알려져 있다.

원본 PCRE(8.x 계열)는 8.45를 마지막으로 유지보수가 종료되었고, 지금은 PCRE2(10.x 계열)가 후속 버전으로 보통 "PCRE"라고 부르는 것도 대부분 PCRE2를 가리킨다.

PCRE는 정규표현식의 구현체이니 만큼 강력한 기능을 제공하며, 로그파일같은 방대한 파일에서 특정 문자열 검색뿐만 아니라 복잡한 패턴 분석에 사용되며 보안전문가가 자주 사용하는 **Snort**의 `Signature Rule`에 주로 사용되므로 알아둬야할 필요가 있다고 생각된다.

<br>
<br>

### PCRE와 Regex의 차이
---
우선 PCRE를 이해하기 위해서는 먼저 Regex와의 차이점을 이해해야 하는데 **Regex(Regular Expression)**와 **PCRE(Perl Compatible Regular Expressions)**의 가장 큰 차이는 Regex는 정규표현식이라는 개념이고, <u>PCRE는 이를 구현한 구체적인 정규표현식 엔진 및 문법 계열</u>이라는 점이다.

쉽게 말해, <u>Regex가 큰 개념이라면 PCRE는 그 개념을 구현한 여러 방식 중 하나를 뜻한다.</u>

<br>

| **구분** | **Regex**         | **PCRE**                  |
| :----: | ----------------- | ------------------------- |
|   의미   | 정규표현식이라는 일반적인 개념  | Perl 호환 정규표현식 구현          |
|   범위   | 넓은 개념             | 특정 문법 및 엔진 계열             |
|   문법   | 엔진마다 다름           | Perl 스타일 문법 기반            |
|   특징   | 엔진에 따라 지원 문법이 달라짐 | Perl 스타일의 다양한 정규표현식 기능 지원 |
|   활용   | 문자열 검증, 검색, 치환    | 웹 애플리케이션, 보안 장비, 문자열 분석 등 |

<br>
<br>
<br>
<br>
<br>

## PCRE의 기능
---
#### Suricata/Snort 탐지 룰
- Suricata/Snort의 Signature Rule에서 `pcre` 키워드를 사용해 <u>Payload를 정밀하게 검사할 때 많이 사용</u>함. 하지만 PCRE는 일반적인 content 검색보다 상대적으로 연산 비용이 높을 수 있으므로, 가능한 경우 content와 fast_pattern을 함께 활용하여 탐지 성능을 고려해야 하는 것을 권장함

- E.g. Union-Based SQL Injection 공격을 탐지하는 Snort 룰셋

```
alert http any any -> any any (msg:"Example 1"; content:"union"; nocase; pcre:"/union\s+select/i"; sid:1000001;)
```

<br>

#### WAF 탐지 룰
- ModSecurity에서는 `@rx` 연산자가 PCRE 기반 정규식을 사용함. 이 외에도 WAF 제품에 따라 약간의 문법의 차이가 있을 순 있으나 일반적으로 <u>PCRE를 사용한 더욱 정밀한 트래픽 탐지 룰셋 작성</u>이 가능하다.

- E.g. Union-Based SQL Injection 공격을 탐지하는 WAF 룰셋

```
(?i)(\bUNION\b\s+(ALL\s+)?\bSELECT\b)
```

<br>

#### grep -P로 로그 분석
- `-P` 옵션을 사용하여 PCRE를 통한 정교한 로그파일 분석에 사용. <u>방대하고 복잡한 로그 파일속에서 원하는 문자열을 찾아내는 강력한 방법</u>이기에 보안전문가는 꼭 PCRE의 기본적인 문법을 숙지하는 것이 좋디.

- E.g. 192.168로 시작하는 특정 IP 대역을 로그파일에서 검색하는 명령어

```bash
grep -P '192\.168\.\d+\.\d+' access.log
```

<br>
<br>
<br>
<br>
<br>

## PCRE의 문법
---
### 1. 기본 메타 문자
---

| **메타 문자** | **설명**            | **예시**    |
| --------- | ----------------- | --------- |
| `.`       | 줄바꿈을 제외한 임의의 문자   | `a.c`     |
| `^`       | 문자열 또는 줄의 시작      | `^admin`  |
| `$`       | 문자열 또는 줄의 끝       | `admin$`  |
| `*`       | 앞 문자가 0회 이상 반복    | `ab*c`    |
| `+`       | 앞 문자가 1회 이상 반복    | `ab+c`    |
| `?`       | 앞 문자가 0회 또는 1회 등장 | `ab?c`    |
| `{n}`     | 앞 문자가 정확히 n회 반복   | `a{3}`    |
| `{n,m}`   | 앞 문자가 n~m회 반복     | `a{2,5}`  |
| `[]`      | 지정된 문자 중 하나       | `[abc]`   |
| `()`      | 그룹화 및 캡처          | `(admin)` |
| `\d`      | 숫자 문자             | `\d+`     |
| `\w`      | 단어 문자             | `\w+`     |
| `\s`      | 공백 문자             | `\s+`     |

<br>
<br>

### 2. Greedy와 Lazy Matching
---
#### Greedy Matching (탐욕적 매칭)
- 가능한 한 많은 문자열을 매칭하려는 방식. 최대한 많이 매칭하고, 실패하면 되돌아감
- `.*`

<br>

#### Lazy Matching (비탐욕적 매칭)
- 가능한 한 적은 문자열을 매칭하려는 방식. 최소한부터 매칭하고, 실패하면 늘려감
- `.*?`

<br>

#### Greedy VS Lazy
- **Greedy VS Lazy** 실제 비교

```bash
# Greedy Matching
echo '<b>bold</b> and <i>italic</i>' | grep -oP '<.*>'
# Output: <b>bold</b> and <i>italic</i>  (전체 하나)


# Lazy Matching
echo '<b>bold</b> and <i>italic</i>' | grep -oP '<.*?>'
# Output:
# <b>
# </b>
# <i>
# </i>
```

<br>
<br>

### 3. Lookaround
---
**Lookaround**는 특정 문자열의 존재 여부를 확인하지만, 확인에 사용된 문자열 자체는 매칭 결과에 포함시키지 않고 앞뒤 조건만 검사하는 기능으로 <u>로그에서 값만 깔끔하게 뽑을 때 특히 유용</u>하다.

크게 **Lookahead(전방탐색)**와 **Lookbehind(후방탐색)**로 구분

| **구분**                           | **문법**         | **의미**               |
| -------------------------------- | -------------- | -------------------- |
| Positive Lookahead<br>(긍정 전방탐색)  | `(?=pattern)`  | 뒤에 특정 조건이 존재하는 경우 매칭     |
| Negative Lookahead<br>(부정 전방탐색)  | `(?!pattern)`  | 뒤에 특정 조건이 존재하지 않는 경우 매칭 |
| Positive Lookbehind<br>(긍정 후방탐색) | `(?<=pattern)` | 앞에 특정 조건이 존재하는 경우 매칭     |
| Negative Lookbehind<br>(부정 후방탐색) | `(?<!pattern)` | 앞에 특정 조건이 존재하지 않는 경우 매칭 |

<br>

#### Positive Lookahead
- E.g. 특정 확장자를 포함하는 파일 경로 추출

```bash
grep -oP '[\w./-]+(?=.*\.php)' /var/log/nginx/access.log
```

<br>

#### Negative Lookahead
- E.g. 정상 응답 코드(200)를 제외한 HTTP 상태 코드 추출

```bash
grep -oP 'status=(?!200)\d{3}' /var/log/nginx/access.log
```

<br>

#### Positive Lookbehind
- E.g. URL의 id 파라미터 값만 추출

```bash
grep -oP '(?<=id=)[^& ]+' /var/log/nginx/access.log
```

<br>

#### Negative Lookbehind
- E.g. 주석 처리되지 않은 IP 주소 추출

```bash
grep -oP '(?<!#)\b\d{1,3}(?:\.\d{1,3}){3}\b' /var/log/syslog
```

<br>
<br>

### 4. Capture Group과 Backreference
---
이 외에도 **Capture Group**을 이용하여 정규표현식에서 특정 부분의 문자열을 그룹으로 지정하여 추출할 수 있고, 이후 **Backreference** 기능을 사용하여 앞에서 캡처한 그룹을 다시 참조하는 편리하고 강력한 기능이 존재한다.

<br>
<br>
<br>
<br>
<br>

## 마무리
---
**PCRE**는 기존의 정규표현식을 상회하는 강력한 기능들을 가지고있어 사용법만 익힌다면 방대한 자료에서 원하는 값을 손쉽게 찾을 수 있다.

하지만 강력한 기능만큼 복잡도도 증가하기에 성능 문제 및 설정 오류에 따른 <mark>ReDoS</mark><sup>[](#footnote_1)</sup>공격도 고려해야 하는 등의 주의점도 존재하는만큼 사용법을 숙지하여 올바르게 사용해야 한다.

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

## Footnote
---
> <a name="footnote_1">ⓐ</a> ReDoS: 정규표현식 엔진의 과도한 백트래킹(Backtracking)을 유발하여 CPU 자원을 소모시키는 서비스 거부 공격이다.

<br>
<br>
<br>

## Reference
---
- [PCRE (Perl Compatible Regular Expressions)](https://latte-is-horse.tistory.com/22)
- [PCRE(Perl Compatible Regular Expressions): 강력한 문자열 패턴 매칭 라이브러리](https://rupijun.tistory.com/entry/PCREPerl-Compatible-Regular-Expressions-%EA%B0%95%EB%A0%A5%ED%95%9C-%EB%AC%B8%EC%9E%90%EC%97%B4-%ED%8C%A8%ED%84%B4-%EB%A7%A4%EC%B9%AD-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC#21-%EC%A3%BC%EC%9A%94-%ED%8A%B9%EC%A7%95)
- [PCRE(Perl Compatible Regular Expressions, 펄 호환 정규 표현식) 패턴](https://m.blog.naver.com/moonv11/220339786270)
- [pcre 문법, preg](https://zerq.tistory.com/77)
- [Snort3 룰 학습_추가자료(Payload Detection Rule Options->pcre)_정규표현식](https://velog.io/@emergency99/%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9DRegular-Expression)
- [SNORT 정규표현식의 이해](https://ceon.tistory.com/49)
- [정규표현식 (Regular Expression)](https://www.minzkn.com/linuxkernel/pages/regex.html)

<br>

[^1]: 출처: https://www.reddit.com/r/javascript/comments/1en23zj/regex_powerful_and_readable_regexes_rivaling/
