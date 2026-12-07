---
title: "[DreamHack] welcome"
description: "[DreamHack] (#Misc) \"welcome\" 문제 풀이"
author: bin
date: 2026-11-21 09:00:00 +0800
categories: [Wargame, DreamHack, DH-Misc]
tags: [Wargame, DreamHack, Misc]
pin: false
math: true
mermaid: false
image:
 path: https://bangjeongbin.github.io/TIL-Blog/assets/img/posts/common/dreamhack-logo.png
 alt: DreamHack
---
> **[문제 바로가기](https://dreamhack.io/wargame/challenges/27)**
{: .prompt-tip }

<br>
<br>

| <img data-v-a13de9cc="" src="https://static.dreamhack.io/main/v2/img/eye.c8e10f6.svg"><br>Views | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><svg width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg"><path fill="currentColor" d="M2.8 15.5c-.4 0-.8-.3-.8-.8v-13c0-.4.3-.8.8-.8s.8.3.8.8v.5h10.1c.4 0 .8.3.8.8 0 .1 0 .2-.1.3l-1.2 3.1 1.2 3.1c.1.2.1.5-.1.7-.1.2-.4.3-.6.3H3.6v4.3c0 .4-.4.7-.8.7zM3.6 9h9l-.9-2.3c-.1-.2-.1-.4 0-.6l.9-2.3h-9V9z"/></svg></span><br>Solvers | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTMiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxMyAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggaWQ9IlVuaW9uIiBkPSJNMTIuNSAxLjg3NUg5Ljg3NVYwLjg3NUM5Ljg3NSAwLjgwNjI1IDkuODE4NzUgMC43NSA5Ljc1IDAuNzVIOC44NzVDOC44MDYyNSAwLjc1IDguNzUgMC44MDYyNSA4Ljc1IDAuODc1VjEuODc1SDQuNzVWMC44NzVDNC43NSAwLjgwNjI1IDQuNjkzNzUgMC43NSA0LjYyNSAwLjc1SDMuNzVDMy42ODEyNSAwLjc1IDMuNjI1IDAuODA2MjUgMy42MjUgMC44NzVWMS44NzVIMUMwLjcyMzQzOCAxLjg3NSAwLjUgMi4wOTg0NCAwLjUgMi4zNzVWMTIuNzVDMC41IDEzLjAyNjYgMC43MjM0MzggMTMuMjUgMSAxMy4yNUgxMi41QzEyLjc3NjYgMTMuMjUgMTMgMTMuMDI2NiAxMyAxMi43NVYyLjM3NUMxMyAyLjA5ODQ0IDEyLjc3NjYgMS44NzUgMTIuNSAxLjg3NVpNMTEuODc1IDEyLjEyNUgxLjYyNVY2LjE4NzVIMTEuODc1VjEyLjEyNVpNMS42MjUgNS4xMjVWM0gzLjYyNVYzLjc1QzMuNjI1IDMuODE4NzUgMy42ODEyNSAzLjg3NSAzLjc1IDMuODc1SDQuNjI1QzQuNjkzNzUgMy44NzUgNC43NSAzLjgxODc1IDQuNzUgMy43NVYzSDguNzVWMy43NUM4Ljc1IDMuODE4NzUgOC44MDYyNSAzLjg3NSA4Ljg3NSAzLjg3NUg5Ljc1QzkuODE4NzUgMy44NzUgOS44NzUgMy44MTg3NSA5Ljg3NSAzLjc1VjNIMTEuODc1VjUuMTI1SDEuNjI1WiIgZmlsbD0iIzhGOTE5NCIvPgo8L3N2Zz4K" width="13" height="14" alt=""></span><br>Publish Date |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                              15633                                              |                                                                                                                                                                                                                       5751                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2020.04.01. 15:00:00                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<br>

## 문제
---
### 문제 설명
---
이 문제는 서버에서 작동하고 있는 서비스(welcome)의 바이너리와 소스 코드가 주어집니다.

서버로부터 얻은 플래그의 내용을 워게임 사이트에 인증하면 점수를 획득할 수 있습니다.

플래그의 형식은 DH{...} 입니다.

<br>
<br>
<br>

### 📜 문제 접속 가이드
---
본 문제는 리눅스에서 네트워크 연결 도구인 Netcat의 nc 명령어를 사용하여 접속할 수 있습니다.

리눅스 환경이 준비되어 있지 않다면, 먼저 [리눅스 환경 구축하기](https://dreamhack.io/lecture/units/environment-setup-for-linux) 강의를 참고하여 리눅스 환경을 구축하시기 바랍니다.

1. Netcat 설치
    
    리눅스 터미널에서 `sudo apt update && sudo apt install -y netcat-openbsd` 명령어를 실행하여 Netcat을 설치합니다.
    
2. 서버 생성
    
    문제 페이지 오른쪽의 **VM 접속하기** 영역에서 **서버 생성하기** 버튼을 클릭합니다.  
    서버 생성이 완료되면 표시되는 접속 정보 중에서 `시스템해킹 문제:` 뒤에 표시되는 `nc [Host] [Port]` 명령어를 확인합니다.
    
    ```yaml
    Host: host1.dreamhack.games
    Port:  1337/tcp → 31337/tcp
    시스템해킹 문제: nc host1.dreamhack.games 1337
    웹해킹 문제: http://host1.dreamhack.games:1337/
    ```
    
3. nc 접속  
    확인한 명령어를 터미널에 붙여 넣고 실행하면 문제 환경에 접속할 수 있습니다.
    
    ```bash
    nc host1.dreamhack.games 1337
    ```

<br>
<br>
<br>

### Environment
---
```
Ubuntu 16.04
Arch:     amd64-64-little
RELRO:    Partial RELRO
Stack:    Canary found
NX:       NX enabled
PIE:      No PIE (0x400000)
```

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
**[1]**. "문제 접속 가이드"에서 설명한 것 처럼 시스템해킹 문제 뒤에 있는 `nc` 명령어를 확인한다.

> **`nc (Netcat)`**    
> TCP/UDP 통신을 직접 테스트하거나 특정 포트가 열려 있는지 확인할 때 사용하는 네트워크 도구
{: .prompt-info }

![image-1](https://lh3.googleusercontent.com/d/1svsrjMOQ1e-LEI3ESf3RDW9NSvDa0GVI)

<br>

**[2]**. 해당 패키지가 설치되어있지 않은 경우엔 설명에 나와있는 명령어를 입력하여 설치를 진행한다.

```bash
sudo apt update && sudo apt install -y netcat-openbsd
```

![image-2](https://lh3.googleusercontent.com/d/15xpMv0k1qZmBSJuIwLMJSizTdhcPrk99)

<br>

**[3]**. `nc` 명령어를 통해 문제 서버에 접속하면 바로 `🚩Flag`를 획득 할 수 있다.

![image-3](https://lh3.googleusercontent.com/d/1FstL5iNCW21HehOAxyNgH_PqcU6o9aU1)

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
DH{5cc72596cba7104569abb37f71b8ccf3}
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
