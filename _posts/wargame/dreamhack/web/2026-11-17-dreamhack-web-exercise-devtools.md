---
title: "[DreamHack] Exercise: DevTools"
description: "[DreamHack] (#Web) \"Exercise: DevTools\" 문제 풀이"
author: bin
date: 2026-11-17 09:00:00 +0800
categories: [Wargame, DreamHack, DH-Web]
tags: [Wargame, DreamHack, Web]
pin: false
math: true
mermaid: false
image:
 path: https://bangjeongbin.github.io/TIL-Blog/assets/img/posts/common/dreamhack-logo.png
 alt: DreamHack
---
> **[문제 바로가기](https://dreamhack.io/wargame/challenges/3197)**
{: .prompt-tip }

<br>
<br>

| <img data-v-a13de9cc="" src="https://static.dreamhack.io/main/v2/img/eye.c8e10f6.svg"><br>Views | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><svg width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg"><path fill="currentColor" d="M2.8 15.5c-.4 0-.8-.3-.8-.8v-13c0-.4.3-.8.8-.8s.8.3.8.8v.5h10.1c.4 0 .8.3.8.8 0 .1 0 .2-.1.3l-1.2 3.1 1.2 3.1c.1.2.1.5-.1.7-.1.2-.4.3-.6.3H3.6v4.3c0 .4-.4.7-.8.7zM3.6 9h9l-.9-2.3c-.1-.2-.1-.4 0-.6l.9-2.3h-9V9z"/></svg></span><br>Solvers | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTMiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxMyAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggaWQ9IlVuaW9uIiBkPSJNMTIuNSAxLjg3NUg5Ljg3NVYwLjg3NUM5Ljg3NSAwLjgwNjI1IDkuODE4NzUgMC43NSA5Ljc1IDAuNzVIOC44NzVDOC44MDYyNSAwLjc1IDguNzUgMC44MDYyNSA4Ljc1IDAuODc1VjEuODc1SDQuNzVWMC44NzVDNC43NSAwLjgwNjI1IDQuNjkzNzUgMC43NSA0LjYyNSAwLjc1SDMuNzVDMy42ODEyNSAwLjc1IDMuNjI1IDAuODA2MjUgMy42MjUgMC44NzVWMS44NzVIMUMwLjcyMzQzOCAxLjg3NSAwLjUgMi4wOTg0NCAwLjUgMi4zNzVWMTIuNzVDMC41IDEzLjAyNjYgMC43MjM0MzggMTMuMjUgMSAxMy4yNUgxMi41QzEyLjc3NjYgMTMuMjUgMTMgMTMuMDI2NiAxMyAxMi43NVYyLjM3NUMxMyAyLjA5ODQ0IDEyLjc3NjYgMS44NzUgMTIuNSAxLjg3NVpNMTEuODc1IDEyLjEyNUgxLjYyNVY2LjE4NzVIMTEuODc1VjEyLjEyNVpNMS42MjUgNS4xMjVWM0gzLjYyNVYzLjc1QzMuNjI1IDMuODE4NzUgMy42ODEyNSAzLjg3NSAzLjc1IDMuODc1SDQuNjI1QzQuNjkzNzUgMy44NzUgNC43NSAzLjgxODc1IDQuNzUgMy43NVYzSDguNzVWMy43NUM4Ljc1IDMuODE4NzUgOC44MDYyNSAzLjg3NSA4Ljg3NSAzLjg3NUg5Ljc1QzkuODE4NzUgMy44NzUgOS44NzUgMy44MTg3NSA5Ljg3NSAzLjc1VjNIMTEuODc1VjUuMTI1SDEuNjI1WiIgZmlsbD0iIzhGOTE5NCIvPgo8L3N2Zz4K" width="13" height="14" alt=""></span><br>Publish Date |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                               595                                               |                                                                                                                                                                                                                       363                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2026.10.19. 15:03:11                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<br>

## 문제
---
### 문제 설명
---
웹사이트에 접속한 뒤, 브라우저의 개발자 도구를 열고 Elements 탭에서 웹페이지를 구성하는 HTML 코드를 살펴보며 숨겨진 플래그를 찾아보세요.

<br>
<br>

### 문제 접속 가이드
---
본 문제는 웹 브라우저에서 HTTP로 접속할 수 있습니다.

1. 서버 생성
    
    문제 페이지 오른쪽의 **VM 접속하기** 영역에서 **서버 생성하기** 버튼을 클릭합니다.  
    서버 생성이 완료되면 표시되는 접속 정보 중에서 `웹해킹 문제:` 뒤에 표시되는 `http://[Host]:[Port]/` 주소를 확인합니다.
    
    ```
    Host: host1.dreamhack.games
    Port:  1337/tcp → 31337/tcp
    시스템해킹 문제: nc host1.dreamhack.games 1337
    웹해킹 문제: http://host1.dreamhack.games:1337/
    ```
    
2. 웹 브라우저로 접속
    
    확인한 주소를 복사해 웹 브라우저의 주소창에 입력하면 문제 환경에 접속할 수 있습니다.
    
    ```
    http://host1.dreamhack.games:1337/
    ```

<br>
<br>

### Hint
---
개발자 도구는 브라우저에 기본으로 포함되어 있으므로 별도의 프로그램을 설치하지 않고 사용할 수 있습니다.  
브라우저에서 웹사이트에 접속한 뒤, 운영체제에 맞는 단축키를 눌러 개발자 도구를 열어보세요.

- **Windows 및 Linux:** 단축키 `F12` 또는 `Ctrl + Shift + I`를 누르세요.
- **macOS:** 단축키 `Fn + F12` 또는 `Command(⌘) + Option(⌥) + I`를 누르세요.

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
**[1]**. 페이지 우측에 `서버 생성하기` 버튼을 클릭하면 사진처럼 VM 접속 주소가 나온다.

![image-1](https://lh3.googleusercontent.com/d/1755TlIvwT_qD00X5mFyYCdtXRvcCGVVP)

<br>

**[2]**. VM에 접속하면 아무것도 없는 빈 화면이 출력되는데 힌트에서 말하는대로 개발자 도구를 열어본다.

![image-2](https://lh3.googleusercontent.com/d/1mvkliH40Glg3NxoMll-Ha0BG7bmy39XN)

<br>

**[3]**. 개발자 도구에서 `Elements` 탭을 확인하면 페이지의 소스코드가 나오는데 로고 이미지가 있는 `<div>` 태그 아래에 `hidden` 속성으로 숨겨진 `🚩Flag`를 확인할 수 있다.

![image-3](https://lh3.googleusercontent.com/d/1xhop-n1-lfPQLn0NEoig692mVLrCqkki)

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
DH{now_u_know_how_to_use_devtools!!}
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
- 
