## 멤버 비밀번호 변경 운영 설정

Firebase Authentication에서 Google 로그인을 켜고 관리자 페이지 도메인을 승인한다. 신뢰할 수 있는 관리자 환경에서 담당자의 Firebase Auth UID에 불리언 사용자 클레임 `admin: true`를 부여한다. 서비스 계정 키를 웹에 배포하지 않는다.

Firestore 운영 규칙에서 기존 members 문서의 passwordHash 변경은 관리자에게만 허용해야 한다. 기존 update 허용식 전체에 아래 조건을 AND로 결합하고, 관리자에게는 passwordHash 단독 변경을 허용한다. 겹치는 경로의 write 허용 규칙도 함께 점검한다.

```
!request.resource.data.diff(resource.data).affectedKeys().hasAny(['passwordHash'])
|| (request.auth != null && request.auth.token.admin == true)
```

관리자 단독 변경 허용식은 다음과 같다.

```
allow update: if request.auth != null && request.auth.token.admin == true
  && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['passwordHash']);
```

기존 가입(create), 계정 삭제 및 이동 권한은 별도로 점검한다. 운영 반영 전 테스트 계정으로 일반 사용자의 해시 수정 거부, 관리자 변경 성공, 기존 비밀번호 거부 및 새 비밀번호 로그인 성공을 확인한다.
