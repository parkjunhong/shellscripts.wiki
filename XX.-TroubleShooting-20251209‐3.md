## 요청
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