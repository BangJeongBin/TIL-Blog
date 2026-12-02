---
title: "[DreamHack] Matryoshka"
description: "[DreamHack] (#Misc) \"Matryoshka\" 문제 풀이"
author: bin
date: 2026-11-18 09:00:00 +0800
categories: [Wargame, DreamHack, DH-Misc]
tags: [Wargame, DreamHack, Misc]
pin: false
math: true
mermaid: false
image:
 path: https://bangjeongbin.github.io/TIL-Blog/assets/img/posts/common/dreamhack-logo.png
 alt: DreamHack
---
> **[문제 바로가기](https://dreamhack.io/wargame/challenges/3139)**
{: .prompt-tip }

<br>
<br>

| <img data-v-a13de9cc="" src="https://static.dreamhack.io/main/v2/img/eye.c8e10f6.svg"><br>Views | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><svg width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg"><path fill="currentColor" d="M2.8 15.5c-.4 0-.8-.3-.8-.8v-13c0-.4.3-.8.8-.8s.8.3.8.8v.5h10.1c.4 0 .8.3.8.8 0 .1 0 .2-.1.3l-1.2 3.1 1.2 3.1c.1.2.1.5-.1.7-.1.2-.4.3-.6.3H3.6v4.3c0 .4-.4.7-.8.7zM3.6 9h9l-.9-2.3c-.1-.2-.1-.4 0-.6l.9-2.3h-9V9z"/></svg></span><br>Solvers | <span style="display:inline-flex; align-items:center; gap:4px; white-space:nowrap;"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTMiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxMyAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggaWQ9IlVuaW9uIiBkPSJNMTIuNSAxLjg3NUg5Ljg3NVYwLjg3NUM5Ljg3NSAwLjgwNjI1IDkuODE4NzUgMC43NSA5Ljc1IDAuNzVIOC44NzVDOC44MDYyNSAwLjc1IDguNzUgMC44MDYyNSA4Ljc1IDAuODc1VjEuODc1SDQuNzVWMC44NzVDNC43NSAwLjgwNjI1IDQuNjkzNzUgMC43NSA0LjYyNSAwLjc1SDMuNzVDMy42ODEyNSAwLjc1IDMuNjI1IDAuODA2MjUgMy42MjUgMC44NzVWMS44NzVIMUMwLjcyMzQzOCAxLjg3NSAwLjUgMi4wOTg0NCAwLjUgMi4zNzVWMTIuNzVDMC41IDEzLjAyNjYgMC43MjM0MzggMTMuMjUgMSAxMy4yNUgxMi41QzEyLjc3NjYgMTMuMjUgMTMgMTMuMDI2NiAxMyAxMi43NVYyLjM3NUMxMyAyLjA5ODQ0IDEyLjc3NjYgMS44NzUgMTIuNSAxLjg3NVpNMTEuODc1IDEyLjEyNUgxLjYyNVY2LjE4NzVIMTEuODc1VjEyLjEyNVpNMS42MjUgNS4xMjVWM0gzLjYyNVYzLjc1QzMuNjI1IDMuODE4NzUgMy42ODEyNSAzLjg3NSAzLjc1IDMuODc1SDQuNjI1QzQuNjkzNzUgMy44NzUgNC43NSAzLjgxODc1IDQuNzUgMy43NVYzSDguNzVWMy43NUM4Ljc1IDMuODE4NzUgOC44MDYyNSAzLjg3NSA4Ljg3NSAzLjg3NUg5Ljc1QzkuODE4NzUgMy44NzUgOS44NzUgMy44MTg3NSA5Ljg3NSAzLjc1VjNIMTEuODc1VjUuMTI1SDEuNjI1WiIgZmlsbD0iIzhGOTE5NCIvPgo8L3N2Zz4K" width="13" height="14" alt=""></span><br>Publish Date |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                               687                                               |                                                                                                                                                                                                                       367                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2026.09.04. 17:08:29                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<br>

## 문제
---
### 문제 설명
---
마트료시카 인형을 열면 그 안에서 더 작은 인형이 나오고, 그 인형을 열면 또다시 더 작은 인형이 나타납니다.  
마지막 인형 속에 숨겨진 `flag.txt` 파일을 찾아보세요.

<br>
<br>

### Hint
---
파일을 다운로드한 뒤, 각 단계에서 나타나는 모든 압축 파일을 성공적으로 풀면 `flag.txt` 파일에서 플래그를 확인할 수 있습니다.  
압축 파일은 확장자에 따라 서로 다른 명령어로 풀 수 있습니다. 파일 이름의 마지막 확장자를 확인하고, 다음 설명을 참고하여 압축을 해제해 보세요.

아래의 `example.7z`, `example.gz` 등은 예시 파일 이름입니다.

- **`.7z` 파일:** 리눅스 터미널에서 `7z` 명령어를 사용합니다. `x`는 내부 디렉터리 구조를 유지하며 파일을 꺼내는 명령입니다.
    
    ```bash
    7z x example.7z
    ```
    
    `7z`가 설치되어 있지 않다면, 다음 명령어로 필요한 프로그램을 설치한 뒤 다시 실행하세요.
    
    ```bash
    sudo apt update
    sudo apt install -y p7zip-full
    ```
    
- **`.gz` 파일:** 리눅스 터미널에서 `gzip` 명령어를 사용합니다. `-d`는 압축을 해제하는 옵션입니다. 기본적으로 기존 `.gz` 파일은 압축이 해제된 파일로 대체됩니다.
    
    ```bash
    gzip -d example.gz
    ```
    
- **`.tar` 파일:** 리눅스 터미널에서 `tar` 명령어를 사용합니다. TAR는 여러 파일을 하나로 묶는 아카이브 형식입니다. `-x`는 내부의 파일을 꺼내고, `-f`는 작업할 파일을 지정하는 옵션입니다.
    
    ```bash
    tar -xf example.tar
    ```
    
- **`.zip` 파일:** 리눅스 터미널에서 `unzip` 명령어를 사용하여 압축을 해제합니다.
    
    ```bash
    unzip example.zip
    ```
    
    `unzip`이 설치되어 있지 않다면, 다음 명령어로 필요한 프로그램을 설치한 뒤 다시 실행하세요.
    
    ```bash
    sudo apt update
    sudo apt install -y unzip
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
**[1]**. 페이지 우측에 `문제 파일 받기` 버튼을 클릭하여 압축파일을 받는다.

![image-1](https://lh3.googleusercontent.com/d/1E6TuNIqodmNM96Ja17aX7oKHZtHsX_qs)

<br>

**[2]**. 이후 VM 환경에 다운받은 문제 파일을 이동 후 터미널을 실행. 현재 환경은 Ubuntu Desktop 환경이다.

![image-2](https://lh3.googleusercontent.com/d/1aPJkA4xPOZDKQHR58gxN-lDXeNDl1kt1)

<br>

**[3]**. 문제 파일을 `unzip` 명령어를 통해 압축 해제하면 `flag.zip` 이라는 파일이 나오는데 이후에 해당 파일을 각 압축 형식에 맞는 명령어로 해제하면 될것이라는 예측이 된다.

![image-3](https://lh3.googleusercontent.com/d/1yZbR1wbk0g6gy7NRuFc2-XlbujLoL1gp)

<br>

**[4]**. 힌트에 제시된 명령어를 사용하여 차례로 압축을 해제한다. 진행중 오류메시지가 뜨는 경우는 해당 패키지가 존재하지 않는 경우이므로 힌트에 제시된 명령어를 통해 패키지를 다운 받고 다시 시도하여 진행한다.

- 사용한 명령어

```bash
# 1. flag.zip
unzip flag.zip
```

```bash
# 2. flag.7z
# x: 압축 해제 시 디렉터리 유지 옵션
7z x flag.zip
```

```bash
# 3. flag.tar
# -xf: 대상 아카이브(압축) 해제 옵션
tar -xf flag.tar
```

```bash
# 4. flag.txt.gz
# -d: 압축 해제 옵션 (Decompress)
gzip -d flag.txt.gz
```

![image-4](https://lh3.googleusercontent.com/d/1PwnDpuEFJ68UoXJUAy_DgS2YSP1xNA3z)

<br>

**[5]**. 마지막으로 `flag.txt` 파일을 확인하여 `🚩Flag`를 확인한다.

```bash
cat flag.txt
```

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
DH{e0b113cc0458385352695a3b7370c9b1}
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
