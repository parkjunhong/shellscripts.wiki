# 요청
<pre>
>>>
아래 기능에 따라서 명령어 수행단계의 credential 노출을 제어해.

# 사전에 알아야 할 내용)
* '옵션'과 <expr>의 위치는 무관함 <-- 이미 적용됨
* <expr>은 '옵션'에 해당하는 않는 문자열  <-- 이미 적용됨
* <expr>은 반드시 문자열이 {} 으로 감싸져야 함. <-- 이미 적용됨
* '비밀번호/open ssh 비밀키 파일 경로'가 감춰진 목록: masking list
* '비밀번호/open ssh 비밀키 파일 경로'가 노출된 목록: plain list

# 기능정의)

[연결정보 목록]
1. ssh-cmd -l [Enter Key]: "masking list"를 대상으로  '서버 접속'을 진행
2. ssh-cmd -l -s [Enter Key]: "plain list"를 대상으로  '서버 접속'을 진행
3. ssh-cmd -l <expr> [Enter Key]: <expr>의 검색결과가 적용된 "masking list"를 대상으로 '서버 접속'을 진행
4. ssh-cmd -l -s <expr> [Enter Key]: <expr>의 검색결과가 적용된 "plain list"를 대상으로 '서버 접속'을 진행

[서버접속]
1. ssh-cmd [Enter Key]: "masking list"를 대상으로  '서버 접속'을 진행
2. ssh-cmd <expr> [Enter Key]: <expr>의 검색결과가 적용된 "masking list"를 대상으로 '서버 접속'을 진행

* '서버 접속(connect)'은 '--show-credential | -s' 옵션을 지원하지 않음.

[연결정보 수정]
1. ssh-cmd -m [Enter Key]: "plain list"를 대상으로  '연결정보 수정'을 진행
2. ssh-cmd -m <expr> [Enter Key]: <expr>의 검색결과가 적용된 "plain list"를 대상으로 '연결정보 수정'을 진행

* '정보수정(modify)'는 '--show-credential | -s' 옵션을 지원하지 않음.

[연결정보 삭제]
1. ssh-cmd -d [Enter Key]: "masking list"를 대상으로 '연결정보 삭제'을 진행
2. ssh-cmd -d <expr> [Enter Key]: <expr>의 검색결과가 적용된 "masking list"를 대상으로 '연결정보 삭제'을 진행

* '정보삭제(delete)'는 '--show-credential | -s' 옵션을 지원하지 않음.

[연결정보 그룹이동]
1. ssh-cmd -mg [Enter Key]: "masking list"를 대상으로 '연결정보 그룹이동'을 진행
2. ssh-cmd -mg <expr> [Enter Key]: <expr>의 검색결과가 적용된 "masking list"를 대상으로 '연결정보 그룹이동'을 진행

* '그룹이동(move-group)'은 '--show-credential | -s' 옵션을 지원하지 않음.

1. 코드 수정이 간단한 경우 내가 직접할 수 있도록 수정되는 코드의 "수정 전 / 수정 후" 위치와 내용을 명확히 작성해 줘. 수정할 코드가 너무 많은 경우는 전체 코드를 제공해 주고.
2. 개발요구서(SR_v1.8.4)는 v1.8.3을 기준으로 '추가/수정/삭제'된 내용만 새로 작성하고,
   나머지 내용은 그대로 유지해.
</pre>

---

# 진행


## 1. 최종 동작 정리 (명령어별 credential 노출 정책)

### 1.1 용어

* **masking list**: credential 칼럼이 항상
  `****************` (고정 16글자) 로 표시되는 목록
* **plain list**: credential 칼럼에 실제 값(비밀번호/키 경로)이 보이는 목록
* `-s | --show-credential`:
  **“연결정보 목록(-l)”에서만** masking / plain 전환에 사용
  (connect / modify / delete / move-group 에서는 **무시** 또는 **사용 불가**)

---

### 1.2 명령어별 정책

#### A. 연결정보 목록

| 명령                     | 목록 타입   | 비고                   |
| ---------------------- | ------- | -------------------- |
| `ssh-cmd -l`           | masking | `-s` 없으면 무조건 masking |
| `ssh-cmd -l -s`        | plain   | `-s` 있을 때만 plain     |
| `ssh-cmd -l {expr}`    | masking | 검색 필터 + masking      |
| `ssh-cmd -l -s {expr}` | plain   | 검색 필터 + plain        |

> 여기서 `{expr}` 는 이미 구현된 규칙 그대로
> (“옵션이 아니고, `{` `}` 로 감싼 문자열”) 이라고 가정.

---

#### B. 서버 접속 (connect)

| 명령               | 목록 타입   | `-s` 지원 여부  |
| ---------------- | ------- | ----------- |
| `ssh-cmd`        | masking | 지원 안 함 (무시) |
| `ssh-cmd {expr}` | masking | 지원 안 함 (무시) |

* connect 흐름에서 **선택용 목록**은 항상 masking list.
* 사용자가 `-s` 를 줘도 **목록은 무조건 masking**.

---

#### C. 연결정보 수정 (modify)

| 명령                  | 목록 타입 | `-s` 지원 여부  |
| ------------------- | ----- | ----------- |
| `ssh-cmd -m`        | plain | 지원 안 함 (무시) |
| `ssh-cmd -m {expr}` | plain | 지원 안 함 (무시) |

* **선택용 목록 + 수정 전/후 preview** 모두 **plain list**.
* 즉, `-m` 이 들어오면, `-s` 와 관계없이 **무조건 평문**으로 보여줌.

---

#### D. 연결정보 삭제 (delete)

| 명령                  | 목록 타입   | `-s`        |
| ------------------- | ------- | ----------- |
| `ssh-cmd -d`        | masking | 지원 안 함 (무시) |
| `ssh-cmd -d {expr}` | masking | 지원 안 함 (무시) |

* 삭제 대상 선택용 목록 + 삭제 대상 preview는 **항상 masking**.

---

#### E. 연결정보 그룹 이동 (move-group)

| 명령                   | 목록 타입   | `-s`        |
| -------------------- | ------- | ----------- |
| `ssh-cmd -mg`        | masking | 지원 안 함 (무시) |
| `ssh-cmd -mg {expr}` | masking | 지원 안 함 (무시) |

* 그룹 이동에서 보여주는 목록은 **항상 masking**.

---

### 1.3 `--show-credential|-s` 범위 요약

* **적용되는 곳**

  * `ssh-cmd -l ...` (연결정보 목록)
* **무시/지원 안 되는 곳 (항상 고정 모드)**

  * `ssh-cmd` / `ssh-cmd {expr}`       → connect (masking)
  * `ssh-cmd -m [...]`                 → modify (plain)
  * `ssh-cmd -d [...]`                 → delete (masking)
  * `ssh-cmd -mg [...]`                → move-group (masking)

## 2. 변경사항


1. `format_credential_for_display()` 함수 로직 변경
2. `print_raw_as_table_no_index()` 함수에서 credential 처리 방식 변경

나머지 함수들은 그대로 두시면, 이미 잘 짜놓으신 흐름과 연동되어 원하는 동작이 나옵니다.

---

### 2-1. format_credential_for_display() 수정

#### 위치

* `ssh-cmd-v1.sh` 상단 헬퍼 함수들 중에 아래와 같은 함수가 있습니다.

#### 수정 전

```bash
format_credential_for_display() {
  local cred="$1"

  if [[ ! -z "$EXEC_CMD" ]] && [[ "$EXEC_CMD" == "list" ]] && [[ "$SHOW_CREDENTIAL" == "true" ]]; then
    printf '%s' "$cred"
  else
    printf '****************'
  fi
}
```

#### 수정 후

```bash
format_credential_for_display() {
  local cred="$1"

  case "$EXEC_CMD" in
    # [연결정보 목록] (-l | --list-all)
    # - 기본: masking list (****************)
    # - -s / --show-credential 이 있는 경우: plain list
    list)
      if [[ "$SHOW_CREDENTIAL" == "true" ]]; then
        printf '%s' "$cred"
      else
        printf '****************'
      fi
      ;;

    # [연결정보 추가] (-a | --add-connection)
    # - 기본: masking list
    # - -s / --show-credential 이 있는 경우: 미리보기에서만 plain
    add)
      if [[ "$SHOW_CREDENTIAL" == "true" ]]; then
        printf '%s' "$cred"
      else
        printf '****************'
      fi
      ;;

    # [연결정보 수정] (-m | --modify-connection)
    # - 요구사항: "plain list" 를 대상으로 동작
    # - --show-credential 옵션 지원하지 않음 (있어도 무시) → 항상 평문 표시
    modify)
      printf '%s' "$cred"
      ;;

    # [서버 접속], [연결정보 삭제], [연결정보 그룹이동]
    # - 요구사항: 항상 "masking list"
    # - --show-credential 옵션 지원하지 않음 → 항상 마스킹
    connect|delete|move-group)
      printf '****************'
      ;;

    # 그 외 (안전하게 기본은 마스킹)
    *)
      printf '****************'
      ;;
  esac
}
```

#### 이 변경으로 달라지는 동작 요약

* `EXEC_CMD="list"`

  * `ssh-cmd -l` → masking list (credential: `****************`)
  * `ssh-cmd -l -s` 또는 `ssh-cmd -s -l` → plain list (credential: 실제 값)

* `EXEC_CMD="connect"` (`ssh-cmd`, `ssh-cmd {expr}`)

  * 항상 masking list
  * `ssh-cmd -s {expr}` 같이 써도 credential 은 계속 `****************`

* `EXEC_CMD="modify"` (`ssh-cmd -m`, `ssh-cmd -m {expr}`)

  * 목록/미리보기 credential 이 **항상 평문**
  * `-s` 유무와 관계없이 동일 (요구사항: plain list, `--show-credential` 미지원)

* `EXEC_CMD="delete"` (`ssh-cmd -d ...`), `EXEC_CMD="move-group"` (`ssh-cmd -mg ...`)

  * 항상 masking list (credential: `****************`)
  * `-s` 붙여도 그대로 마스킹

* `EXEC_CMD="add"` (`ssh-cmd -a ...`)

  * 기본: 마스킹
  * `ssh-cmd -a -s` 인 경우 **추가 후 미리보기에서만 평문** 표시

---

### 2-2. print_raw_as_table_no_index() 수정

이 함수는 “index 없이 표를 그리는” 함수이고,

* `cmd_list()`에서 전체 목록 출력 시
* add/modify/delete/move-group 의 “미리보기” 출력 시

공통으로 사용됩니다.

현재 코드에서는 **column 명령이 있는 경우** credential 을 그대로 출력하고 있어서,
`format_credential_for_display()` 를 타지 않고 항상 평문이 노출되는 문제가 있습니다.

#### 위치

`ssh-cmd-v1.sh` 안의 아래 함수입니다.

#### 수정 전

```bash
print_raw_as_table_no_index() {
  local raw="$1"

  if [[ -z "$raw" ]]; then
    echo "No connections." >&2
    return 1
  fi

  if command -v column >/dev/null 2>&1; then
    local temp_buffer=""
    local group name host port user cred

    temp_buffer+="Group\tName\tHost\tPort\tUser\tCredential\n"

    while IFS=$'\t' read -r group name host port user cred; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      temp_buffer+="${group}\t${name}\t${host}\t${port}\t${user}\t${cred}\n"
    done <<< "$raw"

    local rendered header_line data_lines header_len separator
    rendered="$(printf "%b" "$temp_buffer" | column -t -s $'\t')"
    header_line="$(printf '%s\n' "$rendered" | head -n 1)"
    data_lines="$(printf '%s\n' "$rendered" | tail -n +2)"
    header_len=${#header_line}
    printf -v separator '%*s' "$header_len" ''
    separator="${separator// /-}"

    printf '%s\n' "$header_line"
    printf '%s\n' "$separator"
    printf '%s\n' "$data_lines"
  else
    printf -- "%s\t%s\t%s\t%s\t%s\t%s\n" "Group" "Name" "Host" "Port" "User" "Credential"
    printf -- "%s\t%s\t%s\t%s\t%s\t%s\n" "-----" "----" "----" "----" "----" "----------"

    local group name host port user cred display_cred
    while IFS=$'\t' read -r group name host port user cred; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      display_cred="$(format_credential_for_display "$cred")"
      printf "%s\t%s\t%s\t%s\t%s\t%s\n" "$group" "$name" "$host" "$port" "$user" "$display_cred"
    done <<< "$raw"
  fi

  return 0
}
```

#### 수정 후

```bash
print_raw_as_table_no_index() {
  local raw="$1"

  if [[ -z "$raw" ]]; then
    echo "No connections." >&2
    return 1
  fi

  if command -v column >/dev/null 2>&1; then
    local temp_buffer=""
    local group name host port user cred display_cred

    temp_buffer+="Group\tName\tHost\tPort\tUser\tCredential\n"

    while IFS=$'\t' read -r group name host port user cred; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      # 여기서 credential 표시 정책을 적용
      display_cred="$(format_credential_for_display "$cred")"
      temp_buffer+="${group}\t${name}\t${host}\t${port}\t${user}\t${display_cred}\n"
    done <<< "$raw"

    local rendered header_line data_lines header_len separator
    rendered="$(printf "%b" "$temp_buffer" | column -t -s $'\t')"
    header_line="$(printf '%s\n' "$rendered" | head -n 1)"
    data_lines="$(printf '%s\n' "$rendered" | tail -n +2)"
    header_len=${#header_line}
    printf -v separator '%*s' "$header_len" ''
    separator="${separator// /-}"

    printf '%s\n' "$header_line"
    printf '%s\n' "$separator"
    printf '%s\n' "$data_lines"
  else
    printf -- "%s\t%s\t%s\t%s\t%s\t%s\n" "Group" "Name" "Host" "Port" "User" "Credential"
    printf -- "%s\t%s\t%s\t%s\t%s\t%s\n" "-----" "----" "----" "----" "----" "----------"

    local group name host port user cred display_cred
    while IFS=$'\t' read -r group name host port user cred; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      display_cred="$(format_credential_for_display "$cred")"
      printf "%s\t%s\t%s\t%s\t%s\t%s\n" "$group" "$name" "$host" "$port" "$user" "$display_cred"
    done <<< "$raw"
  fi

  return 0
}
```

#### 이 변경으로 달라지는 곳

* `cmd_list()` 에서 전체 목록 출력 시
  → `EXEC_CMD="list"` + `SHOW_CREDENTIAL` 값에 따라 masking/plain 적용

* `cmd_add_connection()` 의 “생성된 connection:” 출력
  → `EXEC_CMD="add"` + `SHOW_CREDENTIAL` 값에 따라 preview 에 masking/plain 적용

* `cmd_modify_connection()` 의 “수정 후 connection:” 출력
  → `EXEC_CMD="modify"` 이므로 항상 plain list

* `cmd_delete_connection()` 의 “삭제 대상: preview”
  → `EXEC_CMD="delete"` 이므로 항상 masking list

* `cmd_move_group_connection()` 의 “그룹 변경 후 connection: preview”
  → `EXEC_CMD="move-group"` 이므로 항상 masking list

---

### 2-3. 요구사항과 코드 매핑 정리

요구사항에서 주신 표기를 그대로 코드에 매핑하면 다음과 같습니다.

#### [연결정보 목록]

1. `ssh-cmd -l`

   * `EXEC_CMD="list"`, `SHOW_CREDENTIAL=false`
   * ⇒ masking list (credential: `****************`)

2. `ssh-cmd -l -s` / `ssh-cmd -s -l`

   * `EXEC_CMD="list"`, `SHOW_CREDENTIAL=true`
   * ⇒ plain list (credential: 평문)

3. `ssh-cmd -l {expr}`

   * 위와 동일하지만, `{expr}` 로 filter 된 결과에 대해 masking list

4. `ssh-cmd -l -s {expr}`

   * filter 된 결과에 대해 plain list

#### [서버 접속]

1. `ssh-cmd`

   * `EXEC_CMD="connect"`
   * 선택 리스트/표시는 항상 masking list, `-s` 영향 없음

2. `ssh-cmd {expr}`

   * `EXEC_CMD="connect"`
   * filter 된 masking list 를 대상으로 접속
   * `ssh-cmd -s {expr}` 같이 써도 credential 은 계속 `****************`

#### [연결정보 수정]

1. `ssh-cmd -m`

   * `EXEC_CMD="modify"`
   * 선택 리스트/미리보기: 항상 plain list (credential 평문)

2. `ssh-cmd -m {expr}`

   * `EXEC_CMD="modify"`
   * filter 된 plain list 를 대상으로 수정

> `--show-credential | -s` 는 여기서는 **무시**됩니다. (지원하지 않음)

#### [연결정보 삭제]

1. `ssh-cmd -d`

   * `EXEC_CMD="delete"`
   * 선택 리스트/미리보기: masking list

2. `ssh-cmd -d {expr}`

   * filter 된 masking list 대상으로 삭제

> `--show-credential | -s` 무시 (항상 masking)

#### [연결정보 그룹이동]

1. `ssh-cmd -mg`

   * `EXEC_CMD="move-group"`
   * 선택 리스트/미리보기: masking list

2. `ssh-cmd -mg {expr}`

   * filter 된 masking list 대상으로 그룹 이동

> `--show-credential | -s` 무시 (항상 masking)


---

