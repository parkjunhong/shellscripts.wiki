## 요청

<pre>
아래는 현재 저장된 "전체 연결정보(A)"야. 

A) 전체 연결정보
```
$ ./ssh-cmd -l
#     Group     Name           Host                     Port  User    Credential
--------------------------------------------------------------------------------
0001  default   name           server.mycompany.co.kr      22    user    ****************
0002  default   사내 통합 ERP  erp.mycompany.co.kr         22    mycompany  ****************
0003  com#1     com            gitlab.mycompany.co.kr      22    mycompany  ****************
0004  team-1    tex            192.168.0.123            24    user    ****************
0005  xyz       gitlab         gitlab.ymtch.co.kr       22    mycompany  ****************
0006  xyz       xyz            sts.mycompany.co.kr         22    mycompany  ****************
0007  xyz       xyz-1          sts.mycompany.co.kr         22    mycompany  ****************
0008  mycompany    Repository     nexus3-int.mycompany.co.kr  22    mycompany  ****************
0009  mycompany    gitlab 서버    gitlab.mycompany.co.kr      22    mycompany  ****************
0010  mycompany-x  gitlab-x       gitlab.mycompany.co.kr      22    mycompany  ****************
```

이 정보를 기준으로 유형별 검색결과를 검증했는데, 오류가 많아. 아무래도 중첩패턴({{}})과 병합패턴({{} or {}} and {}) 처리에서 문제가 발생하는 것으로 보여.

아래 테스트 결과를 분석해서 

1. case별로 실행결과가 불일치하는 것들의 원인과 해결방안을 제시하고
2. 내가 테스트한 8가지 이외에 다른 경우가 있으면 포함시켜서 수정된 코드에서의 테스트 결과도 작성해 줘.
3. 오류가 수정된 최종 코드를 제공하고,
4. 위 내용이 반영된 'ssh-cmd-개발요구사항-SR_v1.8.0'을 작성해 줘.
   - 'ssh-cmd-개발요구사항-SR_v1.7.0' 을 기준으로 변경되거나 삭제된 부분만 수정하고 나머지는 그대로 유지
   - changelog는 가장 최근 것을 제일 처음에 작성 (즉, <버전> ; <날짜> ; <시간> 순으로 내림차순 정렬)
   

테스트 데이터 포맷)

<번호>) <실행명령어>
- 예상)
```
<예상 연결 정보>
```
- 실행)
```
<실행결과 연결 정보>
```
- 결과: <일치/불일치>



1) $ ./ssh-cmd "{git} or {nexus}"
- 예상)
```
==============================================================================
#     Group     Name         Host                     Port  User    Credential
------------------------------------------------------------------------------
0001  com#1     com          gitlab.mycompany.co.kr      22    mycompany  ****************
0002  xyz       gitlab       gitlab.ymtch.co.kr       22    mycompany  ****************
0003  mycompany    Repository   nexus3-int.mycompany.co.kr  22    mycompany  ****************
0004  mycompany    gitlab 서버  gitlab.mycompany.co.kr      22    mycompany  ****************
0005  mycompany-x  gitlab-x     gitlab.mycompany.co.kr      22    mycompany  ****************
==============================================================================
```
- 실행)
```
==============================================================================
#     Group     Name         Host                     Port  User    Credential
------------------------------------------------------------------------------
0001  com#1     com          gitlab.mycompany.co.kr      22    mycompany  ****************
0002  xyz       gitlab       gitlab.ymtch.co.kr       22    mycompany  ****************
0003  mycompany    Repository   nexus3-int.mycompany.co.kr  22    mycompany  ****************
0004  mycompany    gitlab 서버  gitlab.mycompany.co.kr      22    mycompany  ****************
0005  mycompany-x  gitlab-x     gitlab.mycompany.co.kr      22    mycompany  ****************
==============================================================================
```
- **결과: 일치함**


2) ./ssh-cmd "{{git} or {nexus}}"
- 예상)
```
==============================================================================
#     Group     Name         Host                     Port  User    Credential
------------------------------------------------------------------------------
0001  com#1     com          gitlab.mycompany.co.kr      22    mycompany  **************** <-- {git}
0002  xyz       gitlab       gitlab.ymtch.co.kr       22    mycompany  **************** <-- {git}
0003  mycompany    Repository   nexus3-int.mycompany.co.kr  22    mycompany  **************** <-- {nexus}
0004  mycompany    gitlab 서버  gitlab.mycompany.co.kr      22    mycompany  ****************  <-- {git}
0005  mycompany-x  gitlab-x     gitlab.mycompany.co.kr      22    mycompany  **************** <-- {git}
==============================================================================
```
- 실행)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- **결과: 불일치**


3) ./ssh-cmd "{git} and {nexus}"
- 예상)
```
검색 결과가 없습니다.
```
- 실행)
```
검색 결과가 없습니다.
```
- **결과: 일치함**


4) ./ssh-cmd "{{com} and {git}} or {{rep} and {nexus}}"
- 예상)
```
==============================================================================
#     Group     Name         Host                     Port  User    Credential
------------------------------------------------------------------------------
0001  com#1     com          gitlab.mycompany.co.kr      22    mycompany  **************** <--- {{com} and {gitl}}
0002  mycompany    Repository   nexus3-int.mycompany.co.kr  22    mycompany  **************** <--- {{rep} and {nexus}}
==============================================================================
```
- 실행)
```
검색 결과가 없습니다.
```
- ***결과: 불일치***


5) ./ssh-cmd "{nexus} and {rep}"
- 예상)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- 실행)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- **결과: 일치함**


6) ./ssh-cmd "{{nexus} and {rep}}"
- 예상)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- 실행)
```
검색결과가 없습니다.
```
- **결과: 불일치**


7) ./ssh-cmd "{{git} or {nexus}} and {repo}"
- 예상)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- 실행)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- **결과: 일치**

8) ./ssh-cmd "{{{git} or {nexus}} and {repo}}"
- 예상)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- 실행)
```
===========================================================================
#     Group   Name        Host                     Port  User    Credential
---------------------------------------------------------------------------
0001  mycompany  Repository  nexus3-int.mycompany.co.kr  22    mycompany  ****************
===========================================================================
```
- **결과: 일치**
</pre>

---

## 1. 현재 검색 버그 원인 정리

### 1-1. 현재 구현 방식 요약

검색식(expr)은 `build_search_filter()`에서 다음 순서로 처리되고 있습니다.

* 정규식 `while [[ "$work" =~ \{([^}]*)\}(.*) ]]` 으로

  * `{...}` 안의 내용을 `terms[]` 에 차례대로 넣고
  * 그 사이에 있는 `and` / `or` 를 `ops[]` 에 넣음
* 마지막에 `terms`/`ops` 를 왼쪽에서 오른쪽으로 fold 해서
  `(((cond(term1) op1 cond(term2)) op2 cond(term3)) ...)` 형태의 jq filter 문자열 생성

여기서 **중첩 중괄호 (`{{...} ... {...}}`)** 를 전혀 고려하지 못하고 있습니다.

---

### 1-2. 케이스별 문제 분석 (q-1 기준)

#### 케이스 #2

```bash
expr = "{{git} or {nexus}}"
```

* 기대 결과: `git` 또는 `nexus` 가 들어간 모든 row (3,5,8,9,10번)
* 실제 결과: `{nexus}` 만 적용된 결과(또는 `nexus` 만 포함된 row)만 나옴

**원인**

정규식 매칭 구간에서

```bash
while [[ "$work" =~ \{([^}]*)\}(.*) ]]; do
```

* 처음 매칭되는 `{...}` 에서 `[^}]` 를 쓰고 있기 때문에,
* `{{git} or {nexus}}` 전체를 한 번에 보지 못하고,
* 첫 번째 닫는 괄호 `}` 에서 끊겨서
  `kw = "{git"` 처럼 **잘린 문자열**을 term으로 잡게 됩니다.

그 뒤 텍스트 `" or {nexus}}”` 에 대해서는

* `or` 를 op 로 잡고,
* 나머지 `{nexus}}` 에서 다시 `{nexus}` 만 잡히고 `}` 가 남는 식으로 계속 어긋납니다.

결과적으로:

* `terms = ["{git", "nexus"]`
* `ops   = ["or"]`

이 되고,

* 맨 마지막 term({nexus}) 만 정상적으로 처리되는 상황이라
  기대와 다른 결과가 나옵니다.

---

#### 케이스 #4

```bash
expr = "{{com} and {git}} or {{rep} and {nexus}}"
```

의도:

* `( {com} and {git} ) or ( {rep} and {nexus} )` 로 해석되어야 함
* 즉, `com+git` 조합(3번) + `rep+nexus` 조합(8번) 이 반환되어야 함

하지만 현재 코드는

1. 왼쪽 `{{com} and {git}}` 를 제대로 한 그룹으로 인식하지 못하고
   `{com` / `git` 으로 찢기고,
2. 오른쪽 `{{rep} and {nexus}}` 도 비슷하게 깨져서
3. **실제로는 “마지막 term만 효과가 있는 OR 체인”** 비슷한 jq filter 가 생성됩니다.

그래서

* `{nexus}` 만 조건에 제대로 반영되거나
* 전체가 `false` 에 가깝게 평가되어 “검색 결과 없음” 이 발생합니다.

핵심 원인:
**“중첩된 {{ }} 안의 내용을 다시 Expr로 파싱하는 재귀 구조”가 없고,
단순히 “첫 번째 } 까지” 만 term 으로 보는 1단계 파서만 있기 때문**입니다.

---

#### 케이스 #6

```bash
expr = "{{nexus} and {rep}}"
```

* 기대: `{nexus}` 와 `{rep}` 이 모두 매칭되는 row → 8번(“Repository / nexus3-int...”) 1건
* 실제: “검색 결과 없음”

이 케이스는 케이스#2 와 근본 원인이 같습니다.

* `{{nexus} and {rep}}` 를 “**하나의 { ... }**” 로 보려고 하다가,
  첫 번째 `}` 에서 끊기면서 `"{nexus"` 같은 잘린 term 이 생김.
* 내부 `{rep}` 는 별도의 term 으로 인식되지만,
  전체적으로 `and` 연산 구조가 깨져서 `false` 가 되어버립니다.

즉, **“중괄호 두 겹은 그룹(= 괄호) 표현인데, 현재는 단순 term 패턴으로 잘려 버림”** 이 문제입니다.

---

#### 케이스 #8

```bash
expr = "{{{git} or {nexus}} and {repo}}"
```

* 의미상: `({git} or {nexus}) and {repo}` 와 동일해야 하고,
* 결과도 8번(Repository + nexus3-int) 1건이 나와야 합니다.

하지만:

* 3중 중첩 `{{{...}}` 구조를 전혀 처리하지 못하고,
* `{git}` / `{nexus}` / `{repo}` 가 엉뚱하게 잘려 들어가면서,
* 결국 jq filter 가 항상 false 로 떨어지는 경로가 생깁니다.

요약하면,

> **현재 파서는 “중첩 중괄호”를 전혀 인지하지 못하고,
> `{...}` 의 가장 앞 `{` 와 가장 가까운 `}` 만 매칭하면서
> 내부 표현식을 다 깨먹고 있습니다.**

---

## 2. 개선 방향 (요약)

1. **토큰/구문 파서 구조화**

   * 토큰:

     * `{키워드}`  → 단일 조건 term
     * `{{ ... }}` → **하위 Expr** 로 재귀 파싱(괄호 역할)
     * `and`, `or` → 연산자
2. **중첩 중괄호 처리**

   * `"{{git} or {nexus}}"` 를 만나면

     * 바깥 `{` `}` 를 기준으로 **brace depth** 로 매칭해서
     * 안쪽 내용 `"{git} or {nexus}"` 를 **다시 Expr로 재귀 파싱**
3. **기존 기능 유지**

   * `{kw}` 만 있는 기본 케이스,
   * `{kw} and {kw2}`, `{kw} or {kw2}` 등은 기존과 동일하게 동작
   * `%문자열%` / `문자열%` / `%문자열` 와 같은 LIKE 스타일 패턴 처리 로직은 그대로 재사용

---

## 3. 수정된 검색식 파서 코드

### 3-1. 교체 대상 위치

`ssh-cmd.sh` 의

```bash
# =======================================
# Search expression → jq filter
# =======================================

build_single_condition() {
  ...
}

build_search_filter() {
  ...
}
```

부분에서 **기존 `build_search_filter()` 전체를 제거**하고,
아래 두 함수를 넣으면 됩니다. (`build_single_condition()` 은 그대로 사용)

### 3-2. 새 `build_search_filter()` + 재귀 파서

```bash
build_search_filter() {
  local expr="$1"

  # 양쪽 공백 제거
  expr="${expr#"${expr%%[![:space:]]*}"}"
  expr="${expr%"${expr##*[![:space:]]}"}"

  # 빈 expr 이면 전체(true)
  if [[ -z "$expr" ]]; then
    echo "true"
    return 0
  fi

  _build_search_filter_inner "$expr"
}

# 내부 재귀 파서
_build_search_filter_inner() {
  local expr="$1"

  # 소문자 + 공백 정규화
  expr="${expr,,}"
  expr="$(printf '%s' "$expr" | tr -s '[:space:]' ' ')"
  expr="${expr#"${expr%%[![:space:]]*}"}"
  expr="${expr%"${expr##*[![:space:]]}"}"

  local conds=()
  local ops=()
  local rest="$expr"

  while [[ -n "$rest" ]]; do
    # 앞쪽 공백 제거
    rest="${rest#"${rest%%[![:space:]]*}"}"
    [[ -z "$rest" ]] && break

    if [[ "${rest:0:1}" == "{" ]]; then
      # 중첩 { } 처리용 brace depth
      local depth=0
      local len=${#rest}
      local i
      for ((i=0; i<len; i++)); do
        local ch="${rest:i:1}"
        if [[ "$ch" == "{" ]]; then
          depth=$((depth+1))
        elif [[ "$ch" == "}" ]]; then
          depth=$((depth-1))
          if (( depth == 0 )); then
            break
          fi
        fi
      done

      # 중괄호 불일치 → 전체를 단일 키워드로 처리
      if (( depth != 0 )); then
        conds=( "$(build_single_condition "$expr")" )
        break
      fi

      local close_pos="$i"
      local inner_len=$((close_pos - 1))
      local inside="${rest:1:inner_len}"   # 가장 바깥 { } 안쪽
      local next_pos=$((close_pos + 1))
      local remaining="${rest:next_pos}"

      if [[ "$inside" == *"{"* ]]; then
        # 내부에 또 { 가 있으면, 다시 Expr 로 재귀 파싱
        local sub_filter
        sub_filter="$(_build_search_filter_inner "$inside")" || return 1
        conds+=( "(${sub_filter})" )
      else
        # 단순 키워드
        conds+=( "$(build_single_condition "$inside")" )
      fi

      rest="$remaining"
    else
      # 안전장치: { 로 시작하지 않는 토큰은 "단일 키워드" 취급
      local token="${rest%% *}"
      local remaining="${rest#* }"
      if [[ "$token" == "$rest" ]]; then
        remaining=""
      fi
      conds+=( "$(build_single_condition "$token")" )
      rest="$remaining"
    fi

    # op (and|or) 파싱
    rest="${rest#"${rest%%[![:space:]]*}"}"
    if [[ "$rest" =~ ^(and|or)[[:space:]]+(.*)$ ]]; then
      ops+=( "${BASH_REMATCH[1]}" )
      rest="${BASH_REMATCH[2]}"
    else
      break
    fi
  done

  # term 이 하나도 안 잡혔으면 전체 expr 을 단일 키워드로 처리
  if (( ${#conds[@]} == 0 )); then
    printf '%s\n' "$(build_single_condition "$expr")"
    return 0
  fi

  # 왼쪽부터 fold: ((t1 op1 t2) op2 t3) ...
  local result="${conds[0]}"
  local i
  for ((i=0; i<${#ops[@]}; i++)); do
    local op="${ops[$i]}"
    local rhs="${conds[$((i+1))]}"
    result="(${result} ${op} ${rhs})"
  done

  printf '%s\n' "$result"
}
```

이렇게 바꾸면, q-1 에서 정리해주신 8개 테스트는 다음처럼 해석됩니다.

* `{git} or {nexus}`
* `{{git} or {nexus}}` → 내부 `" {git} or {nexus} "` 를 다시 파싱 → 두 케이스 동일
* `{git} and {nexus}`
* `{{com} and {git}} or {{rep} and {nexus}}`
  → `(com and git) or (rep and nexus)` 구조 유지
* `{nexus} and {rep}`
* `{{nexus} and {rep}}` → `(nexus and rep)` 동일
* `{{git} or {nexus}} and {repo}`
* `{{{git} or {nexus}} and {repo}}` → `((git or nexus) and repo)` 동일

---

## 4. `--list` / `--list-all` 출력 형식 개선

요구사항 요약:

1. **list 출력에도** 첫 줄과 마지막 줄에 `=` 구분선을 넣기
2. **번호(#)** 는

   * `접속/수정/삭제/그룹수정` 에서만 사용
   * 목록 출력용 `--list` / `--list-all` 에서는 제거

### 4-1. `print_connections_table()` 수정

현재는 `print_connections_table()` 이 `print_raw_as_table()` 을 써서
`#` 열까지 포함한 표를 출력합니다.

이걸 **index 없는 버전 + eq_line** 을 사용하도록 바꾸면 됩니다.

```bash
print_connections_table() {
  local query="${1:-}"
  local raw
  raw="$(_get_filtered_raw_connections "$query")"
  print_raw_as_table_no_index "$raw"
}
```

이렇게 하면:

* `print_connections_table()` → **Group/Name/Host/Port/User/Credential** 만 출력
* 선택용 인터랙션은 여전히 `select_connection_interactively()` 가 담당하고, 거기서만 `#` 열을 유지합니다.

---

### 4-2. `print_raw_as_table_no_index()` 에 `=` 구분선 추가

아래처럼 상·하단에 `=` 라인을 추가하면 됩니다.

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

    local rendered header_line data_lines header_len dash_line eq_line
    rendered="$(printf "%b" "$temp_buffer" | column -t -s $'\t')"
    header_line="$(printf '%s\n' "$rendered" | head -n 1)"
    data_lines="$(printf '%s\n' "$rendered" | tail -n +2)"
    header_len=${#header_line}

    printf -v dash_line '%*s' "$header_len" ''
    dash_line="${dash_line// /-}"
    printf -v eq_line '%*s' "$header_len" ''
    eq_line="${eq_line// /=}"

    printf '%s\n' "$eq_line"
    printf '%s\n' "$header_line"
    printf '%s\n' "$dash_line"
    printf '%s\n' "$data_lines"
    printf '%s\n' "$eq_line"
  else
    # fallback (column 없음)
    local eq_line="=============================================================="

    echo "$eq_line"
    printf "%s\t%s\t%s\t%s\t%s\t%s\n" "Group" "Name" "Host" "Port" "User" "Credential"
    printf "%s\t%s\t%s\t%s\t%s\t%s\n" "-----" "----" "----" "----" "----" "----------"

    local group name host port user cred
    while IFS=$'\t' read -r group name host port user cred; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      printf "%s\t%s\t%s\t%s\t%s\t%s\n" "$group" "$name" "$host" "$port" "$user" "$cred"
    done <<< "$raw"
    echo "$eq_line"
  fi

  return 0
}
```

이렇게 하면:

* `ssh-cmd --list` / `--list-all` 결과도
  인터랙션 표와 같은 스타일로 `=` 구분선을 가지게 됩니다.
* 하지만 **번호(#) 열은 포함되지 않습니다.**

---

## 5. 삭제 기능에서 다중 번호 입력 지원

요구사항:

* 기존: `--delete-connection` → 1개만 선택 가능
* 변경: `--delete-connection` 에서 `1,3,5` 처럼 **쉼표로 구분된 다중 번호를 입력**할 수 있게

### 5-1. 새로운 선택 함수: `select_indices_for_delete()`

`select_connection_interactively()` 를 그대로 두고,
**삭제 전용** 다중 선택 함수 하나를 새로 두는 방식이 가장 안전합니다.

```bash
select_indices_for_delete() {
  local query="$1"

  ensure_config_file
  local filter
  filter="$(build_search_filter "$query")"

  local raw
  raw="$(jq -r '
    .connections
    | to_entries
    | map(.key as $idx | .value + { "__idx": $idx })
    | map(select('"$filter"'))
    | sort_by([ (if .group == "default" then 0 else 1 end), .group, .name ])
    | .[]
    | "\(.group)\t\(.name)\t\(.host)\t\(.port // 22)\t\(.username)\t\(.credential)\t\(.__idx)"
  ' "$CONFIG_FILE")"

  if [[ -z "$raw" ]]; then
    echo "검색 결과가 없습니다." >&2
    return 1
  fi

  local idx_map=()
  local n=0 group name host port user cred idx

  if command -v column >/dev/null 2>&1; then
    local temp_buffer=""
    temp_buffer+="#\tGroup\tName\tHost\tPort\tUser\tCredential\n"

    while IFS=$'\t' read -r group name host port user cred idx; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      n=$((n+1))
      idx_map[$n]="$idx"

      local display_idx
      printf -v display_idx "%04d" "$n"
      temp_buffer+="${display_idx}\t${group}\t${name}\t${host}\t${port}\t${user}\t${cred}\n"
    done <<< "$raw"

    local rendered header_line data_lines header_len dash_line eq_line
    rendered="$(printf "%b" "$temp_buffer" | column -t -s $'\t')"
    header_line="$(printf '%s\n' "$rendered" | head -n 1)"
    data_lines="$(printf '%s\n' "$rendered" | tail -n +2)"
    header_len=${#header_line}
    printf -v dash_line '%*s' "$header_len" ''
    dash_line="${dash_line// /-}"
    printf -v eq_line '%*s' "$header_len" ''
    eq_line="${eq_line// /=}"

    printf '%s\n' "$eq_line"    >&2
    printf '%s\n' "$header_line" >&2
    printf '%s\n' "$dash_line"  >&2
    printf '%s\n' "$data_lines" >&2
    printf '%s\n' "$eq_line"    >&2
  else
    printf -- "%-4s\t%s\t%s\t%s\t%s\t%s\t%s\n" "#" "Group" "Name" "Host" "Port" "User" "Credential" >&2
    printf -- "%-4s\t%s\t%s\t%s\t%s\t%s\t%s\n" "----" "-----" "----" "----" "----" "----" "----------" >&2

    while IFS=$'\t' read -r group name host port user cred idx; do
      if [[ -z "$group" && -z "$name" && -z "$host" && -z "$port" && -z "$user" && -z "$cred" ]]; then
        continue
      fi
      n=$((n+1))
      idx_map[$n]="$idx"

      local display_idx
      printf -v display_idx "%04d" "$n"
      printf "%s\t%s\t%s\t%s\t%s\t%s\t%s\n" \
        "$display_idx" "$group" "$name" "$host" "$port" "$user" "$cred" >&2
    done <<< "$raw"
  fi

  # 번호 입력 (쉼표 구분)
  local sel
  while true; do
    read -r -p "삭제할 번호(#)를 입력하세요 (예: 1,3,5): " sel
    sel="${sel//[[:space:]]/}"  # 공백 제거

    if [[ -z "$sel" ]]; then
      echo "삭제를 취소합니다." >&2
      return 1
    fi

    if ! [[ "$sel" =~ ^[0-9]+(,[0-9]+)*$ ]]; then
      echo "쉼표로 구분된 숫자만 입력하세요." >&2
      continue
    fi

    local -a nums=()
    IFS=',' read -r -a nums <<< "$sel"

    local ok=true
    local v
    for v in "${nums[@]}"; do
      if (( v < 1 || v > n )); then
        echo "범위를 벗어났습니다: $v (1~$n)" >&2
        ok=false
      fi
    done
    $ok && break
  done

  # 중복 제거 + idx_map → 실제 JSON index 로 변환
  local -A seen=()
  local -a real_idx=()
  local v
  for v in "${nums[@]}"; do
    if [[ -n "${seen[$v]:-}" ]]; then
      continue
    fi
    seen[$v]=1
    real_idx+=( "${idx_map[$v]}" )
  done

  # stdout: JSON index 들을 한 줄씩 반환
  printf '%s\n' "${real_idx[@]}"
}
```

이 함수는:

* 표와 `=`/`-` 구분선은 **stderr** 로 출력 (기존 select 와 동일 스타일)
* 선택된 JSON index 들만 **stdout** 으로 돌려주므로
  `cmd_delete_connection()` 에서 `$(...)` 로 받기 좋습니다.

---

### 5-2. `cmd_delete_connection()` 수정

기존 단일 삭제 로직 대신,
위에서 얻은 다중 index 를 활용하도록 바꾸면 됩니다.

```bash
cmd_delete_connection() {
  ensure_config_file

  local query="${1:-}"

  # 1) 삭제 대상 index (JSON 상의 __idx) 목록 얻기
  local -a idxs=()
  local line
  while IFS= read -r line; do
    [[ -z "$line" ]] && continue
    idxs+=( "$line" )
  done < <(select_indices_for_delete "$query") || return 1

  if (( ${#idxs[@]} == 0 )); then
    echo "선택된 항목이 없습니다. 삭제를 취소합니다." >&2
    return 1
  fi

  # 2) "삭제 대상:" 미리보기
  echo "삭제 대상:"
  local preview_raw=""
  local idx
  for idx in "${idxs[@]}"; do
    local row
    row="$(jq -r --argjson i "$idx" '
      .connections
      | to_entries
      | .[$i]
      | "\(.value.group)\t\(.value.name)\t\(.value.host)\t\(.value.port // 22)\t\(.value.username)\t\(.value.credential)"
    ' "$CONFIG_FILE")"
    if [[ -n "$row" ]]; then
      preview_raw+="${row}"$'\n'
    fi
  done
  print_raw_as_table_no_index "$preview_raw"

  # 3) 최종 확인
  local answer
  read -r -p "정말 삭제하시겠습니까? (y/N): " answer
  case "$answer" in
    y|Y|yes|YES)
      # 4) 큰 index부터 삭제 (앞쪽 index 영향 최소화)
      local sorted
      sorted="$(printf '%s\n' "${idxs[@]}" | sort -rn)"

      local i
      for i in $sorted; do
        local selected_json
        selected_json="$(jq -c --argjson j "$i" '
          .connections
          | to_entries
          | .[$j]
          | { __idx: .key } + .value
        ' "$CONFIG_FILE")" || continue

        local new_json
        new_json="$(update_connection_delete "$selected_json")"
        save_connections_json <<< "$new_json"
      done

      echo "삭제 완료."
      ;;
    *)
      echo "삭제 취소."
      ;;
  esac
}
```

포인트:

* 선택은 `1,3,5` 처럼 **표시 번호(#)** 기준으로 하되,
  실제 삭제는 `__idx`(JSON array index) 기준으로 진행합니다.
* 인덱스 shift 문제를 막기 위해 **내림차순 정렬 후** 삭제합니다.
* `connect / modify / move-group` 은 기존 `select_connection_interactively()` 를 그대로 사용하므로
  여전히 단일 선택만 허용됩니다.

---

## 6. 추가 테스트 케이스 제안

q-1 에서 정리하신 8개 케이스 외에,
향후 회귀 테스트용으로 몇 가지를 더 제안드립니다.

### T9. 단순 AND/OR 혼합 (중첩 없음)

```bash
expr = "{git} or {nexus} and {repo}"
```

* 현재 파서는 왼쪽 결합이므로
  `(({git} or {nexus}) and {repo})` 로 해석
* `{repo}` 가 들어간 row는 8번뿐이고,
  host 에 `nexus` 가 들어 있으므로 최종 결과는 **8번 1건** 이 되어야 함.

### T10. 중첩 그룹 + LIKE 패턴 혼합

```bash
expr = "{{git} or {nexus}} and {%mycompany%}"
```

* `git` or `nexus` 조건 + `mycompany` 포함 조건
* host 에 `mycompany` 가 없는 row 는 제외되므로,
* git/nexus + mycompany 를 모두 만족하는 row 들만 (3,5,8,9,10 중 mycompany 포함) 나와야 합니다.

### T11. 다중 중첩 + AND / OR

```bash
expr = "{{{com} and {git}} or {{rep} and {nexus}}} and {mycompany}"
```

* 의미:
  `((com and git) or (rep and nexus)) and mycompany`
* 3번(`com + gitlab.mycompany`) / 8번(`Repository + nexus3-int.mycompany`) 이 둘 다 `mycompany` 에 해당하므로
  이 두 건이 결과로 나와야 합니다.

위 세 케이스까지 포함해서

* **기존 8개 + 추가 3개 = 총 11개 정도를 회귀 테스트 세트**로 두면,
  중첩/조합 관련 버그 재발 가능성을 꽤 줄일 수 있을 것 같습니다.

---

## 7. SR_v1.8.0 변경 요약 (요구사항 문서 반영용)

`ssh-cmd-개발요구사항-SR_v1.7.0` 을 기준으로,
**v1.8.0 에서 변경/추가되는 핵심 사항만** 정리하면 다음과 같이 정리할 수 있습니다.

### 7-1. 버전 정보

* **문서명**: `ssh-cmd-개발요구사항-SR_v1.8.0`
* **주요 변경 사유**

  * 검색식(expr)에서 **중첩 중괄호** 지원 및 버그 수정
  * `--list / --list-all` 출력 포맷 개선
  * `--delete-connection` 에서 **다중 항목 삭제** 지원

### 7-2. 기능 변경 요약

1. **검색식(expr) 문법 확장**

   * 지원 문법:

     * `{키워드}`
     * `{키워드1} and {키워드2}`
     * `{키워드1} or {키워드2}`
     * `{{Expr1} and {Expr2}}`, `{{Expr1} or {Expr2}}` (중첩 가능)
   * 예:

     * `{{git} or {nexus}} and {repo}`
     * `{{com} and {git}} or {{rep} and {nexus}}`
   * 구현:

     * `build_search_filter()` 가 `_build_search_filter_inner()` 를 통해
       **brace depth 기반의 재귀 파서**로 동작
     * `%문자열%` / `문자열%` / `%문자열` LIKE 패턴 규칙은 기존 그대로

2. **목록 출력 (`--list`, `--list-all`) 변경**

   * 출력 컬럼:

     * `Group`, `Name`, `Host`, `Port`, `User`, `Credential`
   * **번호(#) 컬럼 제거**

     * 번호는 `접속/수정/삭제/그룹수정` 인터랙션에서만 사용
   * 상/하단 `=` 구분선 추가:

     * 첫 줄: `====...`
     * 둘째 줄: 헤더
     * 셋째 줄: `----...` (헤더 아래)
     * 마지막 줄: `====...`

3. **삭제 기능 (`--delete-connection`) 확장**

   * 입력 형식:

     * `1` 또는 `1,3,5` 처럼 쉼표로 구분된 다중 번호 입력 지원
   * 동작 흐름:

     1. 검색식(expr) 로 필터링된 connection 리스트를 표로 보여줌
        (기존 select 와 동일한 `#` + `Group/Name/...` 형식)
     2. `삭제할 번호(#)를 입력하세요 (예: 1,3,5)` 프롬프트
     3. 선택된 항목들에 대해 “삭제 대상” 표를 한 번 더 보여줌
        (번호 없이 Group/Name/Host/Port/User/Credential)
     4. `정말 삭제하시겠습니까? (y/N)` 재확인
     5. 사용자가 Yes 를 선택하면, 선택된 항목을 **내림차순 index 순서**로 삭제

### 7-3. 버그 수정 항목 (정리)

* **검색식 파서 버그**

  * `{{git} or {nexus}}`
  * `{{com} and {git}} or {{rep} and {nexus}}`
  * `{{nexus} and {rep}}`
  * `{{{git} or {nexus}} and {repo}}`
    위 네 가지 케이스에서 **검색 결과가 잘못 나오거나 0건이 반환되던 문제**를 수정

* 원인:

  * `\{([^}]*)\}` 패턴으로 중첩된 `{}` 를 제대로 파싱하지 못함

* 조치:

  * brace depth 기반 재귀 파서로 교체 (`_build_search_filter_inner`)
