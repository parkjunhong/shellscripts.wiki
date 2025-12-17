# `sshctl` 사용법 (SR_v1.2.1)
> bash_completion 을 지원하므로 옵션을 편하게 사용할 수 있음.

---
## 📚 목차
* [🚀 설치](#0-설치-Go-목차)
* [1️⃣ 새로운 ‘연결정보’ 추가 (--add-connection- | -a)](#1%EF%B8%8F⃣-새로운-연결정보-추가---add-connection---a-Go-목차)
* [2️⃣ 연결정보 수정 (--modify-connection- | -m)](#2%EF%B8%8F⃣-연결정보-수정---modify-connection---m-Go-목차)
* [3️⃣ 연결정보 삭제 (--delete-connection- | -d)](#3%EF%B8%8F⃣-연결정보-삭제---delete-connection---d-Go-목차)
* [4️⃣ 그룹 이동 (--move-group-connection- | -mg)](#4%EF%B8%8F⃣-그룹-이동---move-group-connection---mg-Go-목차)
* [5️⃣ 비밀번호 일괄변경 (`--modify-credential | -mc`)](#5️⃣-비밀번호-일괄변경----modify-credential----mc-Go-목차)
* [6️⃣ 접속](#6️⃣-접속-Go-목차)
  * [6-1 🔍 검색 기반 접속](#6-1--검색-기반-접속-Go-목차)
    * [6-1-1 🚀 바로 접속 (`--number | -n`)](#quick-connect---number---n-Go-목차)
  * [6-2 📋 전체 목록 조회 (--list-all)](#6-2--전체-목록-조회----list-all-Go-목차)

---
## 0. 설치 ([Go 목차](#-목차))
아래 내용을 복사(`아이콘 이용`)해서 `terminal`화면에서 실행을 합니다.

### ⚙️ `curl`
```
# 1. 다운로드
curl -fsSL --output install-sshctl https://raw.githubusercontent.com/parkjunhong/shellscripts/refs/heads/main/__.installation/install-sshctl

# 2. 실행권한
chmod +x install-sshctl

# 3. 설치 실행 (-y: 묻지 않고 설치)
./install-sshctl -y

```

### ⚙️ `wget`
```
# 1. 다운로드
wget --header='Cache-Control: no-cache' https://raw.githubusercontent.com/parkjunhong/shellscripts/refs/heads/main/__.installation/install-sshctl -O install-sshctl

# 2. 실행권한
chmod +x install-sshctl

# 3. 설치 실행 (-y: 묻지 않고 설치)
./install-sshctl -y

```
---

## 1️⃣ 새로운 ‘연결정보’ 추가 (`--add-connection | -a`) ([Go 목차](#-목차))
### 💻 실행

```bash
$ sshctl --add-connection
```

### ⏱️ 예시 흐름

```bash
$ sshctl --add-connection 
❓ 그룹명을 입력하세요 [default]: dev
❓ 이름(Name)을 입력하세요 (예: api, db, cache): api
❓ host_type (ipv4|ipv6|domain) [ipv4]: domain
❓ host (예: api.mycompany.co.kr 또는 203.0.113.10): api.mycompany.co.kr
❓ port [22]: 2222
❓ username: devop
❓ password (입력 시 화면 표시 안됨): ********

🔐 masterkey 를 사용해 credential 암호화 중...

📋 신규 연결정보 미리보기 (plain)
 - group      : dev
 - name       : api
 - host_type  : domain
 - host       : api.mycompany.co.kr
 - port       : 2222
 - username   : devop
 - credential : P@ssw0rd!   ← 평문

❓ 위 정보로 저장하시겠습니까? [y/N]: y
✅ 신규 연결정보가 저장되었습니다. (#=0007)
```

---

## 2️⃣ 연결정보 수정 (`--modify-connection | -m`) ([Go 목차](#-목차))

### 💻 실행

```bash
$ sshctl --modify-connection
```

### ⏱️ 목록 확인 화면

```bash
📋 수정 가능한 연결 목록
==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0001  default api         db.mycompany.co.kr       22    dbadmin   ************
0002  dev     api         api.mycompany.co.kr      2222  devop     ************
0003  ops     bastion     bastion.mycompany.co.kr  22    ops        ************
```

### ⏱️ 수정 흐름

```bash
❓ 수정할 # 번호를 입력하세요: 0002

✏️ 필드를 수정합니다. Enter 입력 시 기존 값 유지
❓ group [dev]:
❓ name [api]:
❓ host_type (ipv4|ipv6|domain) [domain]:
❓ host [api.mycompany.co.kr]:
❓ port [2222]: 2200
❓ username [devop]:
❓ password (변경하지 않으면 Enter): ********NEW

🔐 masterkey 암호화 중...

📋 수정 결과 미리보기 (plain)
 - group      : dev
 - name       : api
 - host_type  : domain
 - host       : api.mycompany.co.kr
 - port       : 2200
 - username   : devop
 - credential : NewP@ssw0rd!

❓ 저장하시겠습니까? [y/N]: y
✅ 연결정보가 수정되었습니다. (#=0002)
```

> ✔ modify-preview 는 항상 credential 평문 표시
> ✔ 설정 파일에는 암호문(`ENC::<...>`)으로 저장됨

---

## 3️⃣ 연결정보 삭제 (`--delete-connection | -d`) ([Go 목차](#-목차))

### 💻 실행

```bash
$ sshctl --delete-connection
```

### ⏱️ 예시 화면

```bash
📋 삭제 대상 목록
==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0001  default api         db.mycompany.co.kr       22    dbadmin   ************
0002  dev     api         api.mycompany.co.kr      2200  devop     ************
0003  ops     bastion     bastion.mycompany.co.kr  22    ops        ************

❓ 삭제할 번호 입력 (예: 0002 또는 0001,0003): 0001,0003

⚠️ 삭제 예정 목록
 - #0001 db.mycompany.co.kr  (credential 마스킹)
 - #0003 bastion.mycompany.co.kr (credential 마스킹)

❓ 정말 삭제하시겠습니까? [y/N]: y
✅ 2개의 연결정보가 삭제되었습니다.
```

> ✔ delete-mode 는 credential 평문 노출 절대 없음
> ✔ --show-credential 적용되지 않음

---

## 4️⃣ 그룹 이동 (`--move-group-connection | -mg`) ([Go 목차](#-목차))

### 💻 실행

```bash
$ sshctl --move-group-connection
```

### ⏱️ 예시 화면

```bash
📋 그룹 이동 대상 목록
==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0002  dev     api         api.mycompany.co.kr      2200  devop     ************
0004  default cache       cache.mycompany.co.kr    22    cacheusr   ************

❓ 그룹 이동할 번호 입력: 0004
❓ 새 그룹명을 입력하세요: ops

📋 그룹 이동 미리보기
 - #       : 0004
 - from    : default
 - to      : ops
 - name    : cache
 - host    : cache.mycompany.co.kr
 - user    : cacheusr
   (credential 마스킹)

❓ 저장하시겠습니까? [y/N]: y
✅ 그룹이 ops 로 변경되었습니다.
```

---

## 5️⃣ 비밀번호 일괄변경 (`--modify-credential | -mc`) ([Go 목차](#-목차))

> 여러 개의 ‘연결정보’에 동일한 password(credential)를 일괄 적용할 때 사용합니다.

### 💻 실행

```bash
$ sshctl --modify-credential
# 또는
$ sshctl -mc
```

### ✅ 동작

1. 대상 선택
   * `--delete-connection|-d` 처럼 **콤마(,)** 로 여러 번호를 입력하여 대상을 선택합니다.
   * 검색된 목록에서 **credential 은 평문(plain text)** 으로 표시합니다.
2. 비밀번호 변경
   * `--modify-connection|-m` 의 password 입력 UX(마스킹 입력)를 동일하게 사용합니다.
   * 여러 대상을 한 번에 변경하므로 **기본값/이전값 유지(Enter)** 개념은 사용하지 않습니다. (Enter 입력 시 재입력)
3. 변경된 정보 제공
   * 변경 완료 후의 연결정보 목록을 출력합니다.
   * 이때도 **credential 은 평문(plain text)** 으로 표시합니다.

### 🧪 예시

```bash
$ sshctl --modify-credential

=======================================================================
Group      Name     Host           Port   User      Credential
-----------------------------------------------------------------------
1.MYCOM    개발서버  192.168.12.3   22     user      123
2.MYCOM    운영서버  192.168.12.4   22     opuser    123563
=======================================================================
❓  비밀번호를 변경할 번호(#)를 입력하세요. (콤마(,)로 구분해서 입력) [1 ~ 24] : 
-----------------------------------------------------------
 * 🔑  'password' 정보를 입력하세요.
       > []: *******
-----------------------------------------------------------
수정 후 connection:
*****************************************************************
⚙️  configuration: /home/parkjunhong/.sshctl/configuration.conf
⚙️  masterkey    : /home/parkjunhong/.sshctl/masterkey.pem
*****************************************************************
===========================================================
Group    Name     Host          Port  User    Credential
-----------------------------------------------------------
1.MYCOM  개발서버  192.168.12.3  22    user    abcdefg
2.MYCOM  운영서버  192.168.12.4  22    opuser  abcdefg
===========================================================
```

---

## 6️⃣ 접속 ([Go 목차](#-목차))

---

## 6-1 🔍 검색 기반 접속 ([Go 목차](#-목차))

### 6-1-1 🚀 바로 접속 (`--number | -n`) <a id="quick-connect---number---n-Go-목차"></a> ([Go 목차](#-목차))

반복적으로 같은 검색식(`<expr>`)을 사용해서 접속하는 경우,
검색 결과 목록의 **번호(#)** 를 알고 있다면 목록 전체를 다시 출력/선택하지 않고
바로 접속할 수 있습니다.

```bash
# <expr> 뒤에 -n
$ sshctl mycom -n 2

# -n 을 먼저 두고 expr 을 뒤에 둬도 동일
$ sshctl -n 2 mycom
```

동작 규칙:

* `-n|--number` 뒤에는 **반드시 숫자**가 와야 합니다.
* 검색 결과에서 **N번째 연결정보 1건만 출력**하고, 곧바로 접속 절차를 진행합니다.
* N이 1보다 작거나, 검색 결과 개수보다 크면 오류로 종료합니다.
* `-n|--number` 는 **접속(connect) 전용 옵션**이므로,
  `-a|-m|-d|-mg|-mc|-l` 등 다른 모드 옵션과는 함께 사용할 수 없습니다.
* `--config`, `-s|--show-credential` 같은 전역 옵션은 함께 사용 가능합니다.
  (단, 접속 모드에서는 `-s` 로 credential 표시 정책이 바뀌지 않습니다.)

---

```bash
$ sshctl api
```

### 예시 1) 검색 결과 1개 → 자동 접속

```bash
$ sshctl api
🔍 'api' 로 1개의 연결을 찾았습니다.

🚀 SSH 접속을 시작합니다...
[ssh] ssh devop@api.mycompany.co.kr -p 2200
```

### 예시 2) 여러 개 → 선택

```bash
$ sshctl dev
🔍 'dev' 로 2개의 연결을 찾았습니다.

==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0002  dev     api         api.mycompany.co.kr      2200  devop     ************
0007  dev     cache       cache.mycompany.co.kr    22    cacheusr  ************

❓ 접속할 번호를 선택하세요: 0007

🚀 SSH 접속을 시작합니다...
[ssh] ssh cacheusr@cache.mycompany.co.kr -p 22
```

> ✔ 접속 시 credential 평문 출력 없음
> ✔ 내부에서만 복호화 후 sshpass 등에 전달됨

---

## 6-2 📋 전체 목록 조회 – `--list-all` ([Go 목차](#-목차))

### 마스킹 리스트

```bash
$ sshctl --list-all
==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0002  dev     api         api.mycompany.co.kr      2200  devop     ************
0007  dev     cache       cache.mycompany.co.kr    22    cacheusr  ************
```

### 평문 credential 포함 조회

```bash
$ sshctl --show-credential --list-all
==============================================================================
#     Group   Name        Host                     Port  User      Credential
------------------------------------------------------------------------------
0002  dev     api         api.mycompany.co.kr      2200  devop     PlainPass123
0007  dev     cache       cache.mycompany.co.kr    22    cacheusr  /home/cacheusr/.ssh/id_rsa
```

> ✔ show-credential 은 list-all / modify-connection 에서만 평문 허용
> ✔ delete / move-group / connect 에서는 무조건 마스킹 유지

---

---

# Changelog

```
* `v1.2.1`; 2025-12-17 17:45
  * 신규 기능: 검색 결과 번호(#)로 바로 접속 (`-n|--number <N>`)
  * 접속 예: `sshctl <expr> -n N` 또는 `sshctl -n N <expr>`
* `v1.2.0`; 2025-12-17 18:20
  * "비밀번호 일괄변경(--modify-credential|-mc)" 사용법을 추가하고, 위치를 '그룹 이동'과 '접속' 사이로 배치.
  * 접속 관련 챕터 번호를 5→6으로 조정.
* `v1.1.0`; 2025-12-17 17:00
  * 초기 사용법 문서 작성.
```