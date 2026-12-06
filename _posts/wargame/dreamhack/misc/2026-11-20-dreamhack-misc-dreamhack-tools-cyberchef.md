---
title: "[DreamHack] dreamhack-tools-cyberchef"
description: "[DreamHack] (#Misc) \"dreamhack-tools-cyberchef\" 문제 풀이"
author: bin
date: 2026-11-20 09:00:00 +0800
categories: [Wargame, DreamHack, DH-Misc]
tags: [Wargame, DreamHack, Misc]
pin: false
math: true
mermaid: false
image:
 path: https://bangjeongbin.github.io/TIL-Blog/assets/img/posts/common/dreamhack-logo.png
 alt: DreamHack
---
> **[문제 바로가기](https://dreamhack.io/wargame/challenges/270)**
{: .prompt-tip }

<br>
<br>

| <img data-v-a13de9cc="" src="https://static.dreamhack.io/main/v2/img/eye.c8e10f6.svg"><br>Views | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><svg width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg"><path fill="currentColor" d="M2.8 15.5c-.4 0-.8-.3-.8-.8v-13c0-.4.3-.8.8-.8s.8.3.8.8v.5h10.1c.4 0 .8.3.8.8 0 .1 0 .2-.1.3l-1.2 3.1 1.2 3.1c.1.2.1.5-.1.7-.1.2-.4.3-.6.3H3.6v4.3c0 .4-.4.7-.8.7zM3.6 9h9l-.9-2.3c-.1-.2-.1-.4 0-.6l.9-2.3h-9V9z"/></svg></span><br>Solvers | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTMiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxMyAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggaWQ9IlVuaW9uIiBkPSJNMTIuNSAxLjg3NUg5Ljg3NVYwLjg3NUM5Ljg3NSAwLjgwNjI1IDkuODE4NzUgMC43NSA5Ljc1IDAuNzVIOC44NzVDOC44MDYyNSAwLjc1IDguNzUgMC44MDYyNSA4Ljc1IDAuODc1VjEuODc1SDQuNzVWMC44NzVDNC43NSAwLjgwNjI1IDQuNjkzNzUgMC43NSA0LjYyNSAwLjc1SDMuNzVDMy42ODEyNSAwLjc1IDMuNjI1IDAuODA2MjUgMy42MjUgMC44NzVWMS44NzVIMUMwLjcyMzQzOCAxLjg3NSAwLjUgMi4wOTg0NCAwLjUgMi4zNzVWMTIuNzVDMC41IDEzLjAyNjYgMC43MjM0MzggMTMuMjUgMSAxMy4yNUgxMi41QzEyLjc3NjYgMTMuMjUgMTMgMTMuMDI2NiAxMyAxMi43NVYyLjM3NUMxMyAyLjA5ODQ0IDEyLjc3NjYgMS44NzUgMTIuNSAxLjg3NVpNMTEuODc1IDEyLjEyNUgxLjYyNVY2LjE4NzVIMTEuODc1VjEyLjEyNVpNMS42MjUgNS4xMjVWM0gzLjYyNVYzLjc1QzMuNjI1IDMuODE4NzUgMy42ODEyNSAzLjg3NSAzLjc1IDMuODc1SDQuNjI1QzQuNjkzNzUgMy44NzUgNC43NSAzLjgxODc1IDQuNzUgMy43NVYzSDguNzVWMy43NUM4Ljc1IDMuODE4NzUgOC44MDYyNSAzLjg3NSA4Ljg3NSAzLjg3NUg5Ljc1QzkuODE4NzUgMy44NzUgOS44NzUgMy44MTg3NSA5Ljg3NSAzLjc1VjNIMTEuODc1VjUuMTI1SDEuNjI1WiIgZmlsbD0iIzhGOTE5NCIvPgo8L3N2Zz4K" width="13" height="14" alt=""></span><br>Publish Date |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                              6671                                               |                                                                                                                                                                                                                       4316                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2021.08.09. 23:19:53                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<br>

## 문제
---
### 문제 설명
---
드림이가 만든 [https://tools.dreamhack.games/cyberchef](https://tools.dreamhack.games/cyberchef)를 아무도 몰라줘서 드림이가 매우 슬퍼해요. 우리 함께 사용해볼까요?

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
**[1]**. 문제 파일을 다운받으면 `index.html` 이라는 `html` 파일이 나온다. 파일 열람 시 첫째 줄에 임의의 문자열, 둘째 줄에 3개의 암호화, 인코딩알고리즘이 작성되어있다.

![image-1](https://lh3.googleusercontent.com/d/15svYx4nH74wHn3Zssl2n1VuCcr2-Tir_)

<br>

**[2]**. 예상하기로 첫줄에 작성된 문자열이 `🚩Flag`이고, 두번째 줄에 작성된 `Rail Fence → Base64 → ROT13` 순서로 암호화 되었음을 알 수 있다. 

> **`Rail Fence`**    
> 고대 중국에서 쓰이던 암호화 방법으로 글자의 순서를  뒤섞는 것이다. PlainText를 여러 줄에 지그재그로 적은 다음 줄마다 차례로 읽는다. 글자는 그대로이고 순서만 뒤섞인다.
{: .prompt-info }

> **`ROT13`**    
> ROT13(Rotate by 13)은 영어 알파벳을 13글자씩 밀어내어 바꾸는 가장 단순한 치환 암호(카이사르 암호의 일종)이다. 알파벳(`A`~`Z`, `a`~`z`)을 13칸 뒤로 밀어 치환하므로. `A`는 `N`이 되고, `N`은 `A`가 된다.
{: .prompt-info }

<br>

**[3]**. [https://tools.dreamhack.games/cyberchef](https://tools.dreamhack.games/cyberchef)로 이동하여 암호화의 역순으로 복호화하여 `🚩Flag`를 획득한다.

![image-2](https://lh3.googleusercontent.com/d/1IBGTKJhk4soeBkIZtKccyD4dlZ7lNH-7)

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
DH{cyberchef-tools-encoderwwowowowo!!!}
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
- [암호 기법 - 5. 전치기법(Rail fence, 사각행렬)](https://blog.naver.com/okaysungnam/221261088882)
- [레일 펜스 암호(지그재그 암호)와 스키테일: 방법과 변환기](https://www.matweb.cz/ko/rail-fence-cipher-and-scytale-steps-and-converter/)
