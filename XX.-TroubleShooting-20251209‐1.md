## 요구사항
```

"추가사항", "수정사항", "bugfix"을 요청할께.

추가사항)
1. 사용자 입력을 요청하는 내용 맨 앞에는 항상 '물음표 또는 질문'을 의미하는 '이모지'를 추가하고, 요청내용과 겹치가 않게 간격을 추가할 것.
2. 현재 명령어를 수정해줘.
 . --list:  --list-all 
 . --move-group 
2. 현재 명령어에 short options 을 추가해줘.
 . --list-all: -l (--list-all 은 --list 를 변경한 것)
 . --add-connection: -a
 . --modify-connection: -m
 . --delete-connection: -d
 . --move-group-connection: -mg
   도움말에는 당연히 추가해서 작성해 줘.
3. "sshpass 를 자동으로 설치"하는 기능을 확인해줘.
- 연결정보를 생성할 때, auth_type이 'password'인 경우, 
  a. 'configuration' 파일을 갱신한 후,
  b. sshpass가 설치되어 있는지 확인을 한 후
  c. 설치되어 있지 않다면, sshpass 설치를 진행.
- 접속하려고 하는 서버의 auth_type인 'password'인 경우
  a. sshpass가 설치되어 있는지 확인을 한 후
  b. 설치되어 있다면 '접속' 진행.
  c. 설치되어 있지 않다면, 접속을 취소하고 sshpass 설치를 진행.

수정사항)
1. 현재 ssh-cmd 를 실행하면 --connect 와 동일한 옵션으로 처리를 하고 있어.
  아래와 같이 수정해 줘.
  . --connect 옵션 제거
  . ssh-cmd [Entry Key]: 접속 기능 수행 (기존 --connect 와 동일한 기능)
  . ssh-cmd <입력>: <입력>이 '옵션'인지를 확인하고
     a. '옵션'인 경우 '옵션'에 따라 처리
     b. '옵션'이 아닌 경우, '검색어'로 처리 (기존 ssh-cmd --connect <입력>과 동일)

bugfix)
1. '추가, 수정, 삭제'을 요청하면 목록이 나오고, 번호(숫자)를 선택하게 되어 있어.
  이때 숫자가 아니라 다른 값을 입력하면 프로그램이 종료되고 있어.
  아래와 같이 수정해 줘.
    - 빈칸을 입력, 즉 그냥 [Enter Key]를 누르면 정상적으로 종료 처리를 해주고,
      내용은 "<느낌표 이모지> <간격> 프로그램을 종료합니다."
    - 잘못된 값(숫자가 아닌 값)을 입력하면, 다시 입력받도록 수정해 줘.
      내용은 "<느낌표 이모지> <간격> 입력한 값이 올바르지 않습니다. 번호(#)를 선택하세요 (예: 1, 2, 3): "
2. 현재 credential에 '비밀번호'나 'open ssh 비밀키 경로'가 그대로 노출되고 있어.
  아래와 같이 수정해 줘.
   - 기본은 "*"를 고정 16개를 출력.
   - 프로그램 옵션에 "--show-credential | -s" 을 추가해서 입력되는 경우 '평문값'을 제공

진행하기 전에 내가 요청한 내용을 너가 정확히 이해했는지 알고 싶어.
이해한 내용을 다시 한번 나에게 알려줘.
그 이후에 실제로 코드 수정을 진행하자.

이제부터는 코드 수정할 때 파일설명, 함수API, 주석은 항상 유지를 해야 해.
최종 결과물에 가까워지고 있거든.
```

---
내가 이해한 내용을 정리해볼게. (아직 코드 수정은 안 하고, 요구사항만 정리 상태야.)

## 1. 추가사항

### 1-1. 모든 “입력 요청” 프롬프트 앞에 질문 이모지 추가

* 사용자에게 뭔가를 **입력받는 모든 프롬프트** 앞에는
  항상 “물음표/질문 의미의 이모지” + 공백을 붙인다.
* 예)

  * 기존: `번호(#)를 선택하세요 (예: 1, 2, 3):`
  * 변경: `❓  번호(#)를 선택하세요 (예: 1, 2, 3):`
* 적용 대상:

  * `prompt_with_default`, `prompt_with_icon` 내부 `read -p` 메시지
  * 선택 프롬프트(번호 선택)
  * 삭제 확인, 종료 여부 확인 등 **모든** `read -p` 계열 입력 프롬프트

(이모지는 하나로 통일해서 사용할 예정: 예를 들어 `❓  ` 같은 형태.)

---

### 1-2. 명령어 이름/short option 변경

현재 명령어를 다음처럼 바꾼다:

* `--list` → `--list-all`
* `--move-group-connection` 유지 (단, short option 추가)

그리고 short options 추가:

* `--list-all`  ↔ `-l`
* `--add-connection`  ↔ `-a`
* `--modify-connection`  ↔ `-m`
* `--delete-connection`  ↔ `-d`
* `--move-group-connection`  ↔ `-mg`
* 새 옵션 `--show-credential`  ↔ `-s` (자격 정보 표시 여부, 아래 bugfix 2에서 사용)

도움말(Usage)에도 위 long/short 옵션을 모두 반영해서 표시.

(구버전 호환을 위해 `--list`를 alias로 남길지 여부는, 특별히 언급이 없으니 **기본은 새 이름 기준(`--list-all`)으로 구현**하고, 필요하면 나중에 alias 추가하는 식으로 생각하고 있어.)

---

### 1-3. sshpass 자동 설치 로직

`sshpass`는 **“필요할 때 설치”** 하는 방식으로 처리:

1. **연결정보 생성 시(auth_type = password)**

   * a. 먼저 configuration 파일에 새 connection 추가/저장 완료.
   * b. 그 후 `sshpass` 설치 여부 확인.
   * c. 설치되어 있지 않다면, `sshpass` 설치를 시도.

     * 배포판별 패키지 매니저 감지(예: `apt`, `dnf`/`yum`, `zypper` 등)를 통해 설치.
     * 설치 실패 시에는 경고 메시지만 출력하고, connection 정보는 그대로 유지.

2. **접속 시(auth_type = password)**

   * a. 접속하려는 대상 connection이 `auth_type = password`인 경우,
     sshpass 설치 여부 체크.
   * b. 설치되어 있으면 → 기존처럼 `sshpass -p ... ssh ...`로 **바로 접속**.
   * c. 설치되어 있지 않으면:

     * “접속을 취소한다”는 메시지를 출력.
     * sshpass 설치를 진행(자동 설치 시도).
     * 이 때는 **이번 접속은 실패/취소 처리**하고, 사용자가 다시 ssh-cmd를 실행하는 구조.

즉,

* “추가할 때 한 번 설치 시도” + “접속할 때 없으면 설치하고 이번 접속은 취소”.

---

## 2. 수정사항 (명령 해석 방식 변경)

### 2-1. --connect 옵션 제거 & 기본 동작 변경

현재는:

* `ssh-cmd` (그냥 실행) → `--connect`와 동일
* `ssh-cmd --connect <expr>` → 검색 후 선택/접속

변경 후:

1. **--connect 옵션 자체는 제거** (help와 main argument 파싱에서 제외).

2. **기본 동작 정의**

   * `ssh-cmd` (인자 없이 실행):

     * 기존 `--connect ""`와 동일하게,
     * 전체 목록에서 검색 없이 connection 리스트를 보여주고,
     * 번호 선택 후 접속.

   * `ssh-cmd <입력>` (첫 번째 인자 존재):

     1. `<입력>`이 **옵션인지 먼저 판별**

        * 예: `-l`, `--list-all`, `-a`, `--add-connection`, `-m`, `--modify-connection`, `-d`, `--delete-connection`, `-mg`, `--move-group-connection`, `-s`, `--show-credential`, `--config` 등.
        * 이런 경우에는 지금까지처럼 “옵션/서브커맨드 모드”로 처리.

     2. `<입력>`이 **옵션이 아니라면**:

        * `<입력>`은 “검색어(expr)”로 간주.
        * 즉, `ssh-cmd <expr>` == “기존 `ssh-cmd --connect <expr>`” 와 동일한 동작:

          * expr로 필터 → 목록 → 번호 선택 → 접속.

   * `<입력>`이 여러 단어인 경우(예: `ssh-cmd "{dev} and {web}"`)는
     남은 인자들을 하나의 expr로 join해서 전달하는 형태로 구현할 예정.

즉, “connect”라는 명령 이름은 CLI에서 사라지고,
**“인자 유무/형태에 따라 자동으로 connect 모드 또는 옵션 모드로 동작”** 하게 바뀐다.

---

## 3. bugfix

### 3-1. 번호 선택 시 잘못된 입력 처리

현재:

* `select_connection_interactively`에서 목록을 보여주고,
* `번호(#)를 선택하세요 ...` 한 뒤
* 숫자가 아니면 한 번 에러 메시지 찍고 바로 return 1 → 상위가 종료.

변경 후:

1. **빈 입력(그냥 Enter)**

   * 사용자가 아무것도 입력하지 않고 Enter를 치면,
   * “정상 종료”로 간주.
   * 메시지:

     * `❗  프로그램을 종료합니다.`
   * 이때는 selection을 취소하고,

     * 상위 단계(add/modify/delete/cmd_connect 등)는 “사용자가 취소”라고 보고 빠져나오도록 처리.
     * 종료 코드 자체는 0 또는 별도 취소 코드를 쓸 수 있지만, 의미상 “정상 종료” 흐름으로 처리.

2. **잘못된 값(숫자가 아님 or 범위 밖 숫자)**

   * “그 자리에서 다시 입력 받도록” 루프 구조로 수정.
   * 프롬프트 메시지:

     * `❗  입력한 값이 올바르지 않습니다. 번호(#)를 선택하세요 (예: 1, 2, 3): `
   * 즉:

     * 숫자가 아니거나
     * 숫자지만 1..N 범위를 벗어나면
       → 위 메시지를 보여주고 다시 `read` 반복.
     * Enter(빈 문자열)를 친 경우에만 “선택 취소/정상 종료 메세지” 출력 후 함수 종료.

3. 이 변경은

   * `cmd_modify_connection`
   * `cmd_delete_connection`
   * `cmd_move_group_connection`
   * `cmd_connect`
     에서 사용하는 선택 로직에 모두 동일하게 적용됨.

---

### 3-2. credential 마스킹 & --show-credential 옵션

현재:

* table 출력(`--list`, 생성/수정 결과 preview 등)에서
  `credential` 값이 그대로 노출됨 (비밀번호 또는 key path).

변경 후:

1. **기본 동작: 마스킹**

   * 아무 옵션도 없을 때, credential은 항상

     * 16개의 `*` (`"****************"`) 로 고정 출력.

   * 비밀번호인지 key 경로인지 여부와 상관없이,
     “표시될 때는 무조건 16-asterisk”로 본문을 숨김.

   * 적용 범위:

     * `--list-all` / `-l` 목록 출력
     * connection 생성 직후 요약 출력
     * 수정 후 preview 출력
     * 삭제/이동 시 preview 출력 등
       → **모든 표/미리보기에서 동일하게 마스킹 적용**

2. **옵션 `--show-credential | -s` 추가**

   * 이 옵션이 주어진 경우에만 credential을 평문으로 표에 표시.
   * 내부적으로는 전역 플래그:

     * `SHOW_CREDENTIAL=false` (기본)
     * `SHOW_CREDENTIAL=true` (옵션 활성화 시)
       같은 형태로 처리 예정.
   * 마스킹 로직은:

     * 출력할 때(`print_raw_as_table`, `print_raw_as_table_no_index`, `print_single_connection_from_fields`, `print_connection_preview_from_json` 등)에서
       `SHOW_CREDENTIAL` 값을 보고

       * `false` → 항상 `"****************"` 사용
       * `true` → config에 저장된 실제 credential 값 사용

3. credential 값 자체(config 파일 안의 값)는 **그대로 저장**되고,
   **표시할 때만 가리는 방식**이다.

---

## 4. 기타 유지 사항

* 지금까지 만든:

  * 파일 설명 헤더
  * 함수별 API 주석(`##`, `@param`, `@return` 등)
  * 한국어/영어 설명
* 이 구조와 주석들은 **모두 유지**한 상태에서 코드만 수정/추가/변경할 것.

---

이 이해를 기반으로,
다음 단계에서는 실제로 `ssh-cmd.sh` 코드에:

* 명령어/옵션 파싱 변경
* sshpass 자동 설치 로직 추가
* 프롬프트 이모지/메시지 변경
* 선택 로직 bugfix
* credential 마스킹 & `--show-credential` 플래그

를 반영해 줄게.
