## 멤버 비밀번호 변경

관리자 화면에서 팀원 이름과 소속을 확인하고 비밀번호 변경을 선택한다. Google 계정 선택 창에서는 지정된 관리자 계정을 선택한다.

Firebase Authentication에서 Google 로그인을 사용 설정하고 운영 사이트 도메인을 승인한다. Firestore 규칙에서 Google 제공업체, 인증된 이메일 여부, 지정된 관리자 이메일을 함께 검사한다. adminChecks/memberManagement 문서의 서버 읽기와 members 문서의 비밀번호 변경 및 삭제에 같은 검사식을 적용한다. 권한 확인용 문서는 생성하지 않아도 된다. 공개 가입과 기존 밥장 지정 흐름은 각각 create와 isBabjang 단독 update 규칙을 사용한다.
