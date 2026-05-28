# HealthCare Frontend Demo

개인 의료 기록 관리 및 AI 건강 상담 플랫폼 - 프론트엔드 정적 데모

## 구성 파일

| 파일 | 설명 |
|------|------|
| `register.html` | 회원가입 (이름 10자 이내, 비밀번호 12자 이내, 이용약관 동의) |
| `login.html` | 로그인 (5회 실패 시 30초 잠금, 로그인 상태 유지) |
| `main.html` | 내 건강 정보 (기본 정보, 복용 약물, 알러지, 지병, 접종 이력, 자가진단, 보호자 코멘트) |
| `account.html` | 계정 관리 (이름 수정, 보호자 연결, 회원 탈퇴) |

## 실행 방법

별도 서버 없이 `register.html` 파일을 브라우저에서 직접 열면 됩니다.

```
register.html → login.html → main.html
                                 ↓
                           account.html
```

## 기술 스택

- 순수 HTML / CSS / JavaScript (프레임워크 없음)
- 데이터 저장: `localStorage` / `sessionStorage` (DB 미사용 데모)

## 구현 기능

- **REG01** 회원가입: 이메일·이름·비밀번호·이용약관
- **UI01 / ACC01** 로그인·계정 관리: JWT 없이 sessionStorage 기반 인증, 보호자 계정 연결, 회원 탈퇴
- **HLT01** 내 건강 정보: 기본 정보, 복용 약물 CRUD, 알러지 태그, 지병 CRUD, 접종 이력 CRUD, 자가진단 체크리스트, 보호자 코멘트
