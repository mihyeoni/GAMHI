# GAMHI
졸업하자


project/
 ├── app.py          (API + DB 연결)
 ├── db.sql          (테이블 구조)
 ├── .env            (키 저장, Git에는 제외)
 ├── .gitignore
 └── README.md


# Youth Policy Service

기능
- 온통청년 API 데이터 수집
- 정책 DB 저장
- 웹에서 정책 조회

실행 방법

1. DB 생성
mysql에서 db.sql 실행

2. 환경 변수 설정
.env 파일 생성 후 API_KEY 입력

3. 서버 실행
python app.py

4. 프론트 실행
index.html 열기
