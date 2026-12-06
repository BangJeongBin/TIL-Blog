---
title: "[DreamHack] phpreg"
description: "[DreamHack] (#Web) \"phpreg\" 문제 풀이"
author: bin
date: 2026-11-21 09:00:00 +0800
categories: [Wargame, DreamHack, DH-Web]
tags: [Wargame, DreamHack, Web]
pin: false
math: true
mermaid: false
image:
 path: https://bangjeongbin.github.io/TIL-Blog/assets/img/posts/common/dreamhack-logo.png
 alt: DreamHack
---
> **[문제 바로가기](https://dreamhack.io/wargame/challenges/873)**
{: .prompt-tip }

<br>
<br>

| <img data-v-a13de9cc="" src="https://static.dreamhack.io/main/v2/img/eye.c8e10f6.svg"><br>Views | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><svg width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg"><path fill="currentColor" d="M2.8 15.5c-.4 0-.8-.3-.8-.8v-13c0-.4.3-.8.8-.8s.8.3.8.8v.5h10.1c.4 0 .8.3.8.8 0 .1 0 .2-.1.3l-1.2 3.1 1.2 3.1c.1.2.1.5-.1.7-.1.2-.4.3-.6.3H3.6v4.3c0 .4-.4.7-.8.7zM3.6 9h9l-.9-2.3c-.1-.2-.1-.4 0-.6l.9-2.3h-9V9z"/></svg></span><br>Solvers | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTMiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxMyAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggaWQ9IlVuaW9uIiBkPSJNMTIuNSAxLjg3NUg5Ljg3NVYwLjg3NUM5Ljg3NSAwLjgwNjI1IDkuODE4NzUgMC43NSA5Ljc1IDAuNzVIOC44NzVDOC44MDYyNSAwLjc1IDguNzUgMC44MDYyNSA4Ljc1IDAuODc1VjEuODc1SDQuNzVWMC44NzVDNC43NSAwLjgwNjI1IDQuNjkzNzUgMC43NSA0LjYyNSAwLjc1SDMuNzVDMy42ODEyNSAwLjc1IDMuNjI1IDAuODA2MjUgMy42MjUgMC44NzVWMS44NzVIMUMwLjcyMzQzOCAxLjg3NSAwLjUgMi4wOTg0NCAwLjUgMi4zNzVWMTIuNzVDMC41IDEzLjAyNjYgMC43MjM0MzggMTMuMjUgMSAxMy4yNUgxMi41QzEyLjc3NjYgMTMuMjUgMTMgMTMuMDI2NiAxMyAxMi43NVYyLjM3NUMxMyAyLjA5ODQ0IDEyLjc3NjYgMS44NzUgMTIuNSAxLjg3NVpNMTEuODc1IDEyLjEyNUgxLjYyNVY2LjE4NzVIMTEuODc1VjEyLjEyNVpNMS42MjUgNS4xMjVWM0gzLjYyNVYzLjc1QzMuNjI1IDMuODE4NzUgMy42ODEyNSAzLjg3NSAzLjc1IDMuODc1SDQuNjI1QzQuNjkzNzUgMy44NzUgNC43NSAzLjgxODc1IDQuNzUgMy43NVYzSDguNzVWMy43NUM4Ljc1IDMuODE4NzUgOC44MDYyNSAzLjg3NSA4Ljg3NSAzLjg3NUg5Ljc1QzkuODE4NzUgMy44NzUgOS44NzUgMy44MTg3NSA5Ljg3NSAzLjc1VjNIMTEuODc1VjUuMTI1SDEuNjI1WiIgZmlsbD0iIzhGOTE5NCIvPgo8L3N2Zz4K" width="13" height="14" alt=""></span><br>Publish Date |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                              10723                                              |                                                                                                                                                                                                                       5989                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2023.06.24. 09:00:00                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<br>

## 문제
---
### 문제 설명
---
php로 작성된 페이지입니다.

알맞은 Nickname과 Password를 입력하면 Step 2로 넘어갈 수 있습니다.

Step 2에서 `system()` 함수를 이용하여 플래그를 획득하세요.

플래그는 `../dream/flag.txt`에 위치합니다.

플래그의 형식은 DH{...} 입니다.

<br>
<br>

### 문제 수정 내역
---
2023.10.20 소스코드 일부가 패치되었습니다.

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

## 풀이
---
**[1]**. 문제 VM에 연결하면 사진과 같이 `Nickname`과 `Password`를 입력하는 필드와 문 이미지가 보인다. 문제 페이지 상단에 Step1과 Step2가 있는 것을 보아 2번의 문제를 해결해야 할 것을 확인 할 수 있다.

또한 문제 파일을 다운 받으면 `index.php`와 `step2.php`라는 2개의 `php` 소스코드를 확인 할 수 있다.

![image-1](https://lh3.googleusercontent.com/d/1gGyK15HNCnRUAPSCaWl9rdLTZxzx3HSx)

<br>

**[2]**. `index.php` 코드를 살펴보니 실제 비즈니스 로직은 `step2.php`에서 실행되는 것을 확인 할 수 있다.

또한 문제 페이지에서 `' or '1'='1' --` 같은 SQL Injection 공격 구문을 삽입하였는데 단순히 `Wrong nickname or pw` 메시지가 출력되는 것으로 보아 SQL Injection 문제는 아닌 것을 유추할 수 있다.

- `index.php`    
```php
//<form method="post" action="/step2.php">
// 	  <input type="text" placeholder="Nickname" name="input1">
// 	  <input type="text" placeholder="Password" name="input2">
// 	  <input type="submit" value="제출">
// </form>
```

<br>

**[3]**. `step2.php` 코드를 확인 해 보니 "**정규표현식(PCRE)**"을 기준으로 필터링 하는 것을 확인 할 수 있다. 또한 `Nickname`과 `Password`의 정답 문자열이 하드코딩 되어있는데 이로써 정규표현식(PCRE) 필터링을 우회하는 문자열을 입력하여 Step2 로 넘어간다는 것을 알 수 있다.

```php
// Nickname == dnyang0310
// Password == d4y0r50ng+1+13
if ($name === "dnyang0310" && $pw === "d4y0r50ng+1+13") {
	echo '<h4>Step 2 : Almost done...</h4>
			<div class="door_box">
				<div class="door_black"></div>
				<div class="door">
					<div class="door_cir"></div>
				</div>
			</div>';
```

<br>

**[4]**. 정규표현식으로 필터링을 수행하는 코드는 크게 2가지로 보여진다.

- 첫번째 필터링
```php
if (preg_match("/[a-zA-Z]/", $input_pw)) {
	echo "alphabet in the pw :(";
}
```

- 두번째 필터링
```php
$name = preg_replace("/nyang/i", "", $input_name);
$pw = preg_replace("/\d*\@\d{2,3}(31)+[^0-8\"]\!/", "d4y0r50ng", $input_pw);
```

<br>

**[5]**. 정규표현식 해석

- **첫번째 필터링 (preg_match)**
	1. `[ ]`:  문자 클래스
	2. `a-z`: 소문자 알파벳
	3. `A-Z`: 대문자 알파벳

--> `Password`의 입력값은 알파벳은 입력할 수 없음

<br>

- **두번째 필터링 (preg_replace)**
- `$input_name`
	1. `nyang`: "nyang" 문자열과 일치
	2. `i`: 대소문자 구분 없음

--> `Nickname`의 입력값에서 "nyang" 문자열을 삭제

<br>

- `$input_pw`
	1. `\d*`: 숫자 0개 이상 (맨 앞 문자는 숫자로 시작)
	2. `\@`: "@" 문자
	3. `\d{2,3}`: 숫자 2~3개
	4. `(31)+`: "31"이 1회 이상 반복
	5. `[^0-8\"]`: `[^]`은 부정을 의미, 따라서 0~8 또는 큰따옴표가 **아닌** 문자 1개
	6. `\!`: "!" 문자

--> `Password`의 입력값은 위 조건을 만족한 값을 입력하면 **"d4y0r50ng"** 으로 치환되어 통과됨

<br>

최종적으로 입력값은 아래와 같다.

```
Nickname --> dnnyangyang0310
Password --> 0@00319!+1+13
```

<br>

**[6]**. 값을 입력하면 정상적으로 Step 2로 이동하는 것을 확인할 수있다.

![image-2](https://lh3.googleusercontent.com/d/1kofCwmOzChcwkoBlNFL2doZgYQQjlVUB)

<br>

 이후 `Command` 입력 필드에 명령어를 입력하면 서버에서 결과를 출력해주는데 이를 사용하여 `🚩Flag` 경로를 확인한다.

- `flag.txt` 경로 확인 명령어
```bash
ls ../dream
```

- 확인한 디렉터리 구조
```
var/
└── www/
    ├── html/
    │   ├── index.php
    │   └── step2.php
    └── dream/
        └── flag.txt
```

<br>

**[7]**. 바로 `flag.txt` 열람을 시도하면 **"Error!"** 라는 메시지가 출력되는데 아래 `step2.php` 코드를 살펴보면 `/flag/i` 조건으로 대소문자 구분없이 "flag" 문자열을 탐지하는 것을 알 수 있다.

```php
// cmd filtering
else if (preg_match("/flag/i", $cmd)) {
	echo "<pre>Error!</pre>";
}
```

<br>

**[7]**. 리눅스 셸의 와일드카드(`*`) 문자를 사용하여 탐지를 우회하는 명령어를 입력하면 드디어 `🚩Flag`를 획득할 수 있다.

```bash
cat ../dream/f*g.txt
```

![image-3](https://lh3.googleusercontent.com/d/1hYYuMbhavHdn9X9ux6yfDUY3oFgzc4N6)

<br>
<br>
<br>
<br>
<br>

## 🚩 Flag
---
<details>
	<summary><span style="color:red"><strong>Flag 확인</strong></span></summary>
	<pre>
DH{ad866c64dabaf30136e22d3de2980d24c4da617b9d706f81d10a1bc97d0ab6f6}
	</pre>
</details>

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
- [[Dreamhack] phpreg 문제 풀이](https://whitehacking.tistory.com/13)
