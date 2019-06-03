### 2019.03.30 

기획상세 상의

### 2019.04.01 

서버/클라이언트 구성 및 깃 컴플릭트 해결(readme.md, .gitignore).

화면구성 및 API 논의 : 
1. 로그인 ( SNS 검토 )
2. 게시글 ( CRUD, list - likes, reg_date, update_date , user, title, contents, hashtag )
3. 검색 ( title, contents, user, hashtag ), 해시태그 차트( list, count )

### 2019.04.04

공통 : 폴더 구성 완료

client : 
1. next.js , typeScript 적용
2. now 환경설정 및 배포

server : 
1. heroku 환경설정
2. Database 생성 (clearDB)
3. 간략한 Table 생성

### 2019.04.06 Study

### 2019.04.09

client : 
1. 메인화면 작업
2. markdown 기술검토 및 적용

server : 
1. 게시글 등록 및 해시태그 저장
2. 게시글 수정
3. 해시태그 등록 추가

### 2019.04.13 Study

- this binding 개념
- prototype

### 2019.04.16

client : 
1. 글등록 화면 반영
2. contextAPI 적용 및 반영
3. List api 적용 및 반영
4. error page 화면 반영

server : 
1. cors 설정

### 2019.04.19

client : 
1. Post api 적용 및 반영
2. kakao 로그인 작업

server : 
1. kakao 유저 정보 요청 - 닉네임, 이미지
2. uuid제거

### 2019.04.25

client : 
1. like , edit api 적용 및 반영

server : 
1. like, unlike 
2. 글 수정시 hashtag 수정,삭제,등록
3. cors 수정
4. hashtag rank7

### 2019.04.30 (2차 범위 논의)

0. refactoring
1. search : input, tag
2. chart : hash, like
3. paging : more... (4개씩)

### 2019.05.02 

client : 
1. 페이징 처리 
2. 검색 이벤트 추가
server : 
1. like 많은순서 글 나열
2. hashTag 많은 순서 나열
3. 페이징

### 2019.05.09 (추가범위)

0. 인원추가 👍 
1. 메인화면 : 
 - 상위7개 태그 노출 -클릭시 해당 태그 검색리스트
 - 본문 태그 -클릭시 해당 태그 검색 리스트
 - 더보기 버튼 수정
 - 로딩 처리
2. 차트 : 
 - 해시태그 차트 => Bubble Chart
 - 좋아요 차트 => 이쁜 Chart ( 수정 필요 )
3. 마이페이지 : 
 - 회원정보요약 (닉네임, 썸네일, 내가 쓴 글 개수, 최근 로그인 날짜)
 - 내가 쓴 글 리스트 : 제목만 노출, 클릭시 본문모달 => 기존 포스트와 동일하게 동작
 - 내가 좋아요한 글 리스트 : 제목만 노출, 클릭시 본문모달 => 기존 포스트와 동일하게 동작

### 2019.06.01

공식적인 2차 완료.

사이드바 추가됨.

마이페이지, 트렌딩차트(좋아요 비례차트, 해시태그 클라우드차트) 추가됨.

로딩바 추가됨.
