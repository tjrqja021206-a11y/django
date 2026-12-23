# 상품 리뷰 서비스 백엔드 — Django REST 구조 연습

> 상품, 리뷰, 회원 기능을 **앱 단위로 나누고** AI 감성 분석을 연결할 자리를 잡아 본 Django REST Framework 연습 프로젝트

**현재 상태: 구조 설계 단계입니다.** 주소와 앱 구분, 사용자 모델까지 만들었고 각 API의 내용은 아직 비어 있습니다. 완성된 Django 프로젝트는 [ai_dash](https://github.com/tjrqja021206-a11y/ai_dash)에서 볼 수 있습니다.

## 구성

| 앱 | 주소 | 맡을 기능 | 상태 |
|---|---|---|---|
| `accounts` | `/accounts/users/` | 회원 | 사용자 모델과 마이그레이션 완료, API는 틀만 |
| `products` | `/products/` | 상품 등록·조회·수정·삭제 | API 틀 |
| `reviews` | `/reviews/` | 리뷰 등록·조회·수정·삭제 | API 틀 |
| `interactions` | `/interactions/likes/` 등 | 좋아요, 북마크, 댓글, 신고 | 클래스만 선언 |
| `ai_gateway` | `/ai/sentiment/` | 리뷰 감성 분석 요청 | API 틀 |

## 연습한 내용

- 기능별로 앱을 나누고 `apps/` 폴더에 모아 관리
- `AbstractUser`를 상속한 사용자 모델을 **첫 마이그레이션 전에** 지정 (나중에 바꾸면 DB를 다시 만들어야 하기 때문)
- DRF `ViewSet`과 `Router`로 주소 자동 생성
- AI 호출을 별도 앱(`ai_gateway`)으로 분리

## 실행

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install django djangorestframework
python manage.py migrate
python manage.py runserver
```

`requirements.txt`는 AI 모델까지 포함한 개발 환경 전체 목록이라 용량이 큽니다. 지금 코드는 위 두 패키지만으로 실행됩니다.

서버를 켜면 관리자 화면(`/admin/`)은 열리지만, API는 아직 응답을 만들지 않아 호출하면 오류가 납니다.
