# `sshctl` 사용법
> bash_completion 을 지원하므로 


## 1. 새로운 ‘연결정보’ 추가 – `--add-connection`

### 실행

```bash
sshctl --add-connection
```

### 흐름

1. 그룹명 입력 (기본: `default`)
2. host_type 선택 (`private` / `public`)
3. host 입력
4. port 입력 (기본: `22`)
5. auth_type 선택 (`password` / `key`)
6. username / credential 입력

   * 입력 즉시 masterkey로 암호화되어 `ENC::<...>` 형태로 config에 저장
7. 저장 전 preview

   * **추가 모드는 preview에서 username/credential을 항상 평문으로 보여줌**
8. “저장하시겠습니까?” 확인 후 확정

---

## 2. ‘연결정보’ 수정 – `--modify-connection`

### 실행

```bash
sshctl --modify-connection
```

### 흐름

1. 현재 연결 목록 출력

   * 기본: username/credential 마스킹
   * 필요 시:

     ```bash
     sshctl --show-credential --modify-connection
     ```

2. 수정할 번호 선택

3. 항목별로 새 값 입력 (Enter 시 기존 값 유지)

4. username/credential 변경 시, 즉시 암호화 저장

5. 수정 결과 preview

   * **modify 모드 preview는 항상 평문으로 표시**

6. “저장하시겠습니까?” 확인 후 저장

---

## 3. ‘연결정보’ 삭제 – `--delete-connection`

### 실행

```bash
sshctl --delete-connection
```

### 흐름

1. 삭제 대상 목록 출력 (username/credential **마스킹 상태**)
2. 삭제할 번호 입력

   * 단일: `3`
   * 다중: `1,3,5` 처럼 콤마 구분
3. 삭제 대상 preview (여전히 마스킹)
4. “삭제하시겠습니까?” 확인 후 삭제

※ ID는 재정렬하지 않고, 해당 엔트리만 제거.

---

## 4. ‘연결정보’ 그룹 이동 – `--move-group-connection`

### 실행

```bash
sshctl --move-group-connection
```

### 흐름

1. 전체 연결 목록 출력 (마스킹 상태)
2. 다른 그룹으로 이동할 번호 선택
3. 새 그룹명 입력

   * 기존 그룹이면 그쪽으로 이동
   * 없는 이름이면 새 그룹 생성 후 이동
4. 이동 결과 preview (마스킹)
5. “저장하시겠습니까?” 확인 후 저장

---

## 5. 접속

### 5-1. 검색어로 바로 접속

```bash
sshctl <검색어>
```

예)

```bash
sshctl dev
sshctl server01
sshctl 192.168.
```

동작:

1. `<검색어>`로 connection 목록 필터링
2. 결과가 1개면 → 바로 접속
3. 여러 개면 → 목록 출력 후 번호 선택 → 접속

> 이때 username/credential은 화면에 **출력되지 않고**, 내부에서 masterkey로 복호화 후 `ssh` / `sshpass`에만 전달됨.

---

### 5-2. 전체 목록에서 보고 접속 – `--list-all`

```bash
sshctl --list-all
```

* 모든 연결정보를 표로 출력

* 기본은 credential 마스킹

* 평문이 필요하면:

  ```bash
  sshctl --show-credential --list-all
  ```

* 여기서 ID/표시된 값을 보고, 위 5-1 방식으로 검색해서 접속하거나,

* 나중에 `--modify-connection`, `--move-group-connection` 등에서 활용

---
