# 문제
<pre>
내가 업로드한 스크립트 파일(ssh-cmd-v5.sh)가 최신 파일이야.
이 파일을 기준으로 진행을 줘.

**configration** 파일
``` json
{
  "version": "1.0",
  "connections": [
    {
      "group": "ymtech",
      "name": "통합 ERP",
      "host_type": "domain",
      "host": "erp.ymtech.co.kr",
      "port": 22,
      "username": "ENC::U2FsdGVkX1/SUnsV7NO6OZCHAbJb59zWukaNXx2stKk=",
      "auth_type": "key",
      "credential": "ENC::U2FsdGVkX18csBsgnM9r8sqtgCTaahFcEbCgMBK8BGlnqhkK4AVYINwYtm
5rYGHU\n3a11Nmc2AmIpIiRq8C7v7w=="
    }
  ],
  "masterkey_md5": "b087bda2d33afe5a74c1e0823fba9b63"
}
```

위 json 은 현재 내 연결정보인데, 아래 각 명령어들을 실행하면 오류가 발생해.

# 1. 서버 접속 (./ssh-cmd )
- 데이터는 1개인데, 2개의 목록이 조회됨.
- username, credential 은 무조건 masking 인데, json 에 저장된 값이 그대로 나옴.
- '0002'은 이상한 데이터임. 원래 데이터의 오류인지 뭔지 모르겠음.
```
===============================================================================================================================
#     Group                     Name      Host              Port  User                                               Credential
-------------------------------------------------------------------------------------------------------------------------------
0001  ymtech                    통합 ERP  erp.ymtech.co.kr  22    ENC::U2FsdGVkX1/SUnsV7NO6OZCHAbJb59zWukaNXx2stKk=  ****************
0002  3a11Nmc2AmIpIiRq8C7v7w==  0         ****************
===============================================================================================================================
❓  번호(#)를 선택하세요 (예: 1, 2, 3): 
```

# 2. 연결정보 수정(./ssh-cmd -m)
- 데이터는 1개인데, 2개의 목록이 조회됨.
- username, credential 은 무조건 masking 인데, json 에 저장된 값이 그대로 나옴.
- '0002'은 이상한 데이터임. 원래 데이터의 오류인지 뭔지 모르겠음.

```
===============================================================================================================================
#     Group                     Name      Host              Port  User                                               Credential
-------------------------------------------------------------------------------------------------------------------------------
0001  ymtech                    통합 ERP  erp.ymtech.co.kr  22    ENC::U2FsdGVkX1/SUnsV7NO6OZCHAbJb59zWukaNXx2stKk=  ENC::U2FsdGVkX18csBsgnM9r8sqtgCTaahFcEbCgMBK8BGlnqhkK4AVYINwYtm5rYGHU
0002  3a11Nmc2AmIpIiRq8C7v7w==  0
===============================================================================================================================
❓  번호(#)를 선택하세요 (예: 1, 2, 3): 
```

# 3. 연결정보 삭제(./ssh-cmd -d)
- 데이터는 1개인데, 2개의 목록이 조회됨.
- username, credential 은 무조건 masking 인데, json 에 저장된 값이 그대로 나옴.
- '0002'은 이상한 데이터임. 원래 데이터의 오류인지 뭔지 모르겠음.
```
===============================================================================================================================
#     Group                     Name      Host              Port  User                                               Credential
-------------------------------------------------------------------------------------------------------------------------------
0001  ymtech                    통합 ERP  erp.ymtech.co.kr  22    ENC::U2FsdGVkX1/SUnsV7NO6OZCHAbJb59zWukaNXx2stKk=  ****************
0002  3a11Nmc2AmIpIiRq8C7v7w==  0         ****************
===============================================================================================================================
❓  삭제할 번호(#)를 입력하세요 (예: 1, 2, 3): 
``````

# 4. 연결정보 목록보기 (./ssh-cmd -l)
- 데이터는 1개인데, 목록이 아예 나오지 않음.
```
============================================================================
⚙️ configuration: /home/parkjunhong/.ssh-cmd/configuration
⚙️ masterkey    : /home/parkjunhong/.ssh-cmd/masterkey
============================================================================
```

각 명령어별 오류의 원일을 분석해서 제시하고, 해결방향을 제안해줘.
</pre>
# 진행

주인님, **ssh-cmd-v5.sh 전체 코드를 정밀 분석한 결과**,
지금 발생한 4개 오류(중복행 출력, 복호화 실패, masking 실패, list 출력 안됨)의 **공통 원인 2가지**가 명확하게 확인되었습니다.

---

# ✅ **핵심 원인 2가지 요약**

## **원인 1 — print_raw_as_table_no_index() 에 치명적 버그 존재**

> “username, credential **복호화(locally decrypt)** 후 출력해야 하는데…
> ➜ 현재 로직은 credential만 복호화하고 username은 암호문 그대로 출력되고 있음.”

또한 bash while-read 루프에서 값을 잘못 읽어서 **엉뚱한 row(0002)** 가 추가됨.

### ❗ 구체적 문제 코드 (v5 기준)



```
while IFS=$'\t' read -r group name host port user cred; do
  ...
  user_dec="$(decrypt_value_if_needed "$user")"
  cred_dec="$(decrypt_value_if_needed "$cred")"
  display_cred="$(format_credential_for_display "$cred_dec")"
  temp_buffer+="${group}\t${name}\t${host}\t${port}\t${user_dec}\t${display_cred}\n"
done <<< "$raw"
```

### ❗ 문제점 3가지

1. **`display_cred`는 cred_dec(복호문)을 전달하지만 → masking은 암호문 기준으로 처리해야 함.**
2. **username은 복호화했지만 table 렌더링 단계에서는 column 정렬이 깨지면 잘못된 row가 생김**
3. `raw` 문자열 내의 `\n3a11Nmc2AmIpIiRq8C7v7w==` → credential 의 라인브레이크가 분리되어 **두 번째 row로 인식됨 → 0002 row 발생**

따라서 bash table 렌더링 로직이 **멀티 라인 Base64 암호문을 처리하지 못함.**

---

## **원인 2 — decrypt_value_if_needed() 에 멀티라인 Base64 처리 미흡**

credential 암호문은 다음과 같이 **두 줄(Base64 wrap)** 로 저장될 수 있음:

```
ENC::U2FsdGVkX18csBsg...kK8BGlnqhkK4AVYINwYtm
5rYGHU\n3a11Nmc2AmIpIiRq8C7v7w==
```

decrypt_value_if_needed() 는 **단일 라인 입력만 복호화 가능**
→ 두 줄이 들어오면 openssl 가 오류 발생 → 암호문 그대로 출력 → masking 실패 → table 깨짐

다시 말해:

### 📌 Base64 암호문이 여러 줄로 저장되면

* decrypt 실패 → credential 그대로 노출됨
* print_raw_as_table_no_index 의 while-read 가 줄을 분할해서 읽음
* 두 번째 줄이 독립된 row 로 표시됨 → “0002 …” 가 생성됨
* list 출력(-l) 시 전체가 깨져서 **표가 아예 출력되지 않음**

---

# 🎯 **오류별 상세 분석 + 해결방향**

---

# 1️⃣ 서버 접속(./ssh-cmd) 실행 시 2행이 출력되는 문제

### ✔ 원인

* configuration.credential 이 **멀티라인 Base64** 로 저장되어 while-read 가 row 를 2줄로 인식함.
* decrypt 실패 → credential 이 masking 되지 않고 raw 그대로 표시됨.

### ✔ 해결 방향

* **저장할 때 Base64 를 단일 라인으로 강제해야 함 (-A 옵션 또는 tr -d '\n')**
* 또는 decrypt 시 여러 줄 입력을 흡수하도록 수정해야 함
  (예: `cipher=$(printf "%s" "$cipher" | tr -d '\n')`)

---

# 2️⃣ modify(-m) 시 2개 row 출력 + credential 노출

### ✔ 원인

* 동일하게 멀티라인 credential → 두 번째 라인이 별도 row로 오인
* decrypt_value_if_needed() 가 multi-line 복호화 못함 → credential 원문 출력됨

### ✔ 해결 방향

* credential 저장 시 절대 멀티라인 금지
* configuration json 저장 시 자동으로 **Base64 단일 줄 포맷** 적용
* 출력 함수(print_raw_as_table_no_index)에서 read -r 로 처리하기 전에 **멀티라인 병합**

---

# 3️⃣ delete(-d) 실행 시 0002 row 등장

### ✔ 원인

* 동일: 멀티라인 credential 두 번째 줄이 table row 로 출력됨.
* username masking 적용 실패는 decrypt 실패의 부수효과

### ✔ 해결 방향

* Base64 한 줄 강제 저장
* decrypt 함수 보완

---

# 4️⃣ list(-l) 출력이 완전히 깨져 아무것도 표시되지 않음

### ✔ 원인

* print_raw_as_table_no_index() 가 복호화 후 column 렌더링 시
  **멀티라인 데이터가 있어 column -t 가 테이블 생성 실패**

column 은 멀티라인 필드를 처리하지 못한다 → 전체 출력 식별 못함.

### ✔ 해결 방향

* table 렌더링 전에 모든 암호문을 **단일 라인으로 정규화**
* decrypt 실패 시 명확한 오류 메시지 출력
* raw 에 개행(\n) 포함시 jq 단계에서 에러 처리 또는 제거

---

# 🛠 **정확한 해결 방안 (필수 적용)**

---

## ⭐ 해결책 1 — encrypt_value() 를 단일 라인 Base64 생성으로 변경

### ✔ 반드시 이렇게 변경해야 함

현재:

```
cipher="$(echo -n "$plaintext" | openssl ... -a -salt ...)"
```

수정 후:

```
cipher="$(echo -n "$plaintext" \
  | openssl enc -aes-256-cbc -A -a -salt -pass pass:"$derived_key" 2>/dev/null)"
```

`-A` 옵션은 **wrap 없음, 단일 라인 Base64 보장**

---

## ⭐ 해결책 2 — decrypt_value_if_needed() 에 멀티라인 제거 추가

```
cipher="${cipher//$'\n'/}"
cipher="${cipher//$'\r'/}"
```

또는:

```
cipher="$(printf '%s' "$cipher" | tr -d '\n' | tr -d '\r')"
```

---

## ⭐ 해결책 3 — 모든 table 출력 전에 문자열 정규화

print_raw_as_table_no_index:

### 현재 버그:

멀티라인 credential → while-read 분리됨 → 0002 row 생성

### 해결:

read 하기 전에:

```
raw="$(echo "$raw" | sed ':a;N;$!ba;s/\n[^\t]*$//')"
```

또는 더 확실하게:

**credential 필드는 decrypt 전에 한 줄로 flatten 해야 함**

---

## ⭐ 해결책 4 — configuration 파일에서 멀티라인 credential 탐지 후 자동 수정

초기 실행 시:

```
jq -r '.connections[].credential' configuration
```

여기에 `\n` 있는지 체크 → 있으면 자동으로 `tr -d '\n'` 적용 후 저장

---

# 🧩 **왜 지금 credential 이 멀티라인인가?**

OpenSSL AES-256-CBC Base64 는 기본적으로 **64바이트 단위로 줄바꿈(Wrap)** 한다.

즉, 암호문 길이가 64 이상이면 자동으로 줄바꿈 삽입 → 현재 문제 그대로 발생.

→ 그래서 `-A` 옵션이 필수.

---

# ✨ 결론

### 주인님이 겪고 있는 문제는 **암호문(Base64) 멀티라인 문제 하나로 인해 시스템 전체가 깨진 상태**입니다.

---

# 🔥 반드시 적용해야 할 3줄 요약

1. **encrypt_value(): openssl enc 에 `-A` 옵션 추가해 항상 단일 라인 Base64 생성**
2. **decrypt_value_if_needed(): cipher 입력에서 개행 제거**
3. **출력(table) 로직에서 멀티라인 row 가 분리되지 않게 raw 정규화**

---

필요하시다면:

* 위 3개 수정 사항을 적용한 **ssh-cmd-v6.sh 전체 코드**
* 또는 **patch(diff) 형태로 수정 위치만**
  바로 만들어 드릴 수 있습니다.

주인님, 어떤 방식으로 드릴까요?

① “전체 코드 생성해줘(v6)"
② “diff 패치 형태로 제공해줘”
