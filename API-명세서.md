## 유저

순번 | 서비스명 | API일련번호 | API명(영문) | API명(한글) | API 설명 | Resource URI | HTTP Method | 비고 | 사용여부
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | USER | IF-USER-001 | IF-USER-SIGINUP | 회원가입 | 사용자 회원 가입 | /api/user | POST |   | Y
2 | USER | IF-USER-002 | IF-USER-LOGIN | 로그인 | 로그인 | /api/auth/login | POST | email, password | Y
3 | USER | IF-USER-003 | IF-USER-GETMAIL | 메일조회 | 회원 메일 조회 | /api/user/get_mail/{user_id} | GET | Auth 인증 필요 | Y
4 | USER | IF-USER-004 | IF-USER-ALTERPWD | 패스워드수정 | 패스워드 수정 | /api/user/alter_pwd | PUT | Auth 인증 필요 | Y
5 | USER | IF-USER-005 | IF-USER-CHECK | 이메일중복체크 | 이메일 주소 (ID) 중복 체크 | /api/user/check | GET |   | Y

## 자산

## 지출

## 수입



## 오류 접수

순번 | 서비스명 | API일련번호 | API명(영문) | API명(한글) | API 설명 | Resource URI | HTTP Method | 비고 | 사용여부
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
6 | ERROR | IF-ERROR-001 | IF-ERR-POST | 오류접수 | 사용자 오류 내용 등록 | /api/error-report | POST |   | Y
7 | ERROR | IF-ERROR-002 | IF-ERR-GET | 접수내역 | 사용자 오류내용 조회 | /api/error-report/{user_id} | GET |   | Y