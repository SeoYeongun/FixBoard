# FixBoard

Django REST Framework 기반 커뮤니티(Q&A) 게시판 백엔드 — 사용자·게시글·댓글·투표 API

FixBoard는 Django REST Framework로 만든 커뮤니티 게시판 프로젝트입니다. `users`, `posts`, `comments`, `votes` 앱을 분리하고 `ViewSet` + `Router` 중심의 REST API로 구성했습니다. 저장소에는 React(Vite) 프론트엔드가 함께 있으나, 현재는 백엔드 API가 구현 중심이고 프론트엔드는 초기 골격 단계입니다.

## 주요 기능

### 백엔드 (구현됨)

- **회원 (`users`)**
  - `AbstractUser`를 상속한 Custom User 모델 (`nickname`, `profile_image`, `bio`, `points`, `level`, `accepted_answers` 등)
  - 회원가입, 로그인(세션), 로그아웃, 내 정보 조회 API
- **게시글 (`posts`)**
  - 목록·작성·상세·수정·삭제(소프트 삭제: `is_deleted=True`)
  - 작성자는 요청 사용자로 서버에서 자동 지정
  - 상세 조회 시 작성자 본인을 제외하고 조회수 1 증가 (`F('view_count') + 1`)
  - 요청 종류별 Serializer 분리 (`PostListSerializer`, `PostDetailSerializer`, `PostCreateSerializer`)
- **댓글 (`comments`)**
  - 게시글별 댓글 조회(`GET`)·작성(`POST`) — `/api/posts/{id}/comments/`
  - 댓글 ViewSet 조회·수정·삭제 — `/api/comments/`
- **투표 (`votes`)**
  - 추천(+1)/비추천(-1) `Vote` 모델 — 사용자·게시글당 1표 제한(`UniqueConstraint`), 인덱스 설정
  - `vote` / `unvote` 액션 (※ 구현 상태는 아래 "구현 상태 메모" 참고)

### 프론트엔드 (초기 골격)

- React 19 + Vite + React Router 기반 라우팅: `/`(로그인), `/posts`(게시글)
- Axios 인스턴스(`src/api/axios.js`): `http://127.0.0.1:8000/api/` 기준, `localStorage`의 `access` 토큰을 Bearer 헤더에 첨부, 401 시 토큰 갱신 시도
- `LoginPage.jsx`, `PostsPage.jsx`는 아직 화면이 완성되지 않은 골격 파일입니다.

### 준비 중 (스텁)

- `apps/answers`, `apps/tags`, `apps/notifications`: `models.py`와 `views.py`가 비어 있고 연결된 URL도 없습니다.
- `django-filter`가 `INSTALLED_APPS`에 있으나 필터 백엔드 설정은 아직 없습니다.

## 기술 스택

### 백엔드

| 구분 | 내용 |
| --- | --- |
| 언어 / 프레임워크 | Python, Django 4.2.21 |
| API | Django REST Framework (`ViewSet`, `DefaultRouter`) |
| 인증 | `djangorestframework-simplejwt` 설정 및 `JWTAuthentication` 등록 (`SIMPLE_JWT`: access 60분 / refresh 7일) |
| CORS | `django-cors-headers` (`http://localhost:5173` 허용) |
| 이미지 필드 | Pillow (Django `ImageField` 사용) |
| 기타 | `django-filter` |
| 데이터베이스 | SQLite (`backend/db.sqlite3`) |

### 프론트엔드

| 구분 | 내용 |
| --- | --- |
| 라이브러리 | React 19.2.6, React DOM 19.2.6, React Router DOM 7.15.1 |
| 빌드 도구 | Vite 8.0.12, `@vitejs/plugin-react` 6.0.1 |
| 린트 | ESLint 10.3.0 (`eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`) |
| HTTP 클라이언트 | Axios — `src/api/axios.js`에서 import하지만 `package.json` 의존성에는 아직 선언되어 있지 않음 |

> 저장소에 `requirements.txt`가 아직 없습니다. 아래 실행 방법의 `pip install` 목록은 현재 코드의 import와 `settings.py` 설정에서 확인된 패키지를 기준으로 한 예시입니다.

## 디렉터리 구조

```text
FixBoard/
├── backend/
│   ├── config/                 # Django 프로젝트 설정 (settings.py, urls.py, wsgi.py, asgi.py)
│   ├── apps/
│   │   ├── users/              # Custom User, 회원가입·로그인·로그아웃·내 정보
│   │   ├── posts/              # 게시글 CRUD, 소프트 삭제, 조회수, 게시글별 댓글
│   │   ├── comments/           # Comment 모델·Serializer·ViewSet
│   │   ├── votes/              # Vote 모델(추천/비추천), vote/unvote 액션
│   │   ├── answers/            # (스텁)
│   │   ├── tags/               # (스텁)
│   │   └── notifications/      # (스텁)
│   └── manage.py
└── frontend/
    ├── src/
    │   ├── api/                # axios 인스턴스, auth·post API 래퍼
    │   ├── pages/              # LoginPage, PostsPage (골격)
    │   ├── App.jsx             # 라우팅 (/ , /posts)
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

## 로컬 실행 방법

### 사전 준비

- Python 3
- Node.js + npm

### 1) 백엔드

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django djangorestframework djangorestframework-simplejwt django-cors-headers django-filter pillow
python manage.py migrate
python manage.py createsuperuser  # /admin/ 사용 시
python manage.py runserver
```

- 서버 주소: `http://127.0.0.1:8000/`
- API 기본 경로: `http://127.0.0.1:8000/api/`
- 관리자 페이지: `http://127.0.0.1:8000/admin/`
- `backend/config/settings.py`의 `CORS_ALLOWED_ORIGINS`는 `http://localhost:5173`(Vite 기본 포트)으로 설정되어 있습니다.

### 2) 프론트엔드

```bash
cd frontend
npm install
npm install axios   # package.json에 선언되어 있지 않아 별도 설치 필요
npm run dev
```

- Vite 개발 서버 기본 주소: `http://localhost:5173/`
- 현재 `PostsPage.jsx`는 컴포넌트/export 없이 작성된 골격 파일이고 `src/api/axios.js`가 `axios`를 import하지만 `package.json`에 의존성이 선언되어 있지 않아, **프론트엔드 화면은 아직 정상적으로 빌드·실행되지 않습니다.**

## 주요 API 엔드포인트

Base URL: `http://127.0.0.1:8000`

### 인증 (`/api/auth/`)

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| POST | `/api/auth/register/` | 회원가입. `Accept: application/json`이면 201 JSON 응답, 아니면 `next`(기본 `/api/auth/login/`)로 리다이렉트 | 불필요 |
| POST | `/api/auth/login/` | 로그인(Django 세션 로그인). JSON 요청이면 사용자 정보 응답, 아니면 `next`(기본 `/api/posts/`)로 리다이렉트 | 불필요 |
| POST | `/api/auth/logout/` | 로그아웃 | 필요 |
| GET | `/api/auth/me/` | 현재 로그인 사용자 정보 | 필요 |
| GET / POST | `/api/auth/` | 사용자 목록 / 생성 (`UserViewSet` 기본 라우트) | 필요 |
| GET / PUT / PATCH / DELETE | `/api/auth/{id}/` | 사용자 상세 / 수정 / 삭제 (`UserViewSet` 기본 라우트) | 필요 |

### 게시글 (`/api/posts/`)

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| GET | `/api/posts/` | 게시글 목록 (삭제되지 않은 글) | 불필요 |
| POST | `/api/posts/` | 게시글 작성 (`title`, `content`) | 필요 |
| GET | `/api/posts/{id}/` | 게시글 상세 (작성자 본인 외에는 조회수 +1) | 불필요 |
| PUT / PATCH | `/api/posts/{id}/` | 게시글 수정 | 필요 |
| DELETE | `/api/posts/{id}/` | 게시글 삭제 (소프트 삭제) | 필요 |
| GET | `/api/posts/{id}/comments/` | 게시글의 댓글 목록 | 불필요 |
| POST | `/api/posts/{id}/comments/` | 게시글에 댓글 작성 | 필요 |

### 댓글 (`/api/comments/`)

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| GET | `/api/comments/`, `/api/comments/{id}/` | 전체 댓글 목록 / 댓글 상세 | 불필요 |
| PUT / PATCH / DELETE | `/api/comments/{id}/` | 댓글 수정 / 삭제 | 필요 |

### 투표 (`/api/votes/`)

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| GET | `/api/votes/`, `/api/votes/{id}/` | 투표 목록 / 상세 | 불필요 |
| POST | `/api/votes/{id}/vote/` | 추천/비추천 등록 액션 (`vote_type`: `1` 또는 `-1`) ※ | 필요 |
| DELETE | `/api/votes/{id}/unvote/` | 투표 취소 액션 ※ | 필요 |
| PUT / PATCH / DELETE | `/api/votes/{id}/` | 투표 수정 / 삭제 | 필요 |

### 관리자

| 경로 | 설명 |
| --- | --- |
| `/admin/` | Django Admin |

> ※ **구현 상태 메모**
> - 투표 액션(`/api/votes/{id}/vote/`, `/api/votes/{id}/unvote/`)은 현재 `VoteViewSet`의 detail 액션으로 정의되어 `{id}`가 게시글 ID가 아니라 Vote ID로 조회됩니다. 게시글 단위 투표 API로 정리하기 전까지는 참고용으로만 봐주세요.
> - 로그인 API는 세션 로그인만 수행하며 JWT 토큰 발급·갱신 URL은 아직 연결되어 있지 않습니다. (`SIMPLE_JWT` 설정과 `JWTAuthentication` 등록은 되어 있음)
> - `/api/answers/`, `/api/tags/`, `/api/notifications/`은 URL 패턴이 비어 있습니다.

## 환경 변수 및 보안 유의사항

### 환경 변수 (권장)

현재 설정값은 `backend/config/settings.py`에 직접 작성되어 있습니다. 운영 환경에서는 아래 값을 환경 변수나 `.env`로 분리하는 것을 권장합니다.

| 변수 | 현재 코드에서의 설정 | 설명 |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | `settings.py`에 하드코딩 | Django `SECRET_KEY` |
| `DJANGO_DEBUG` | `True` | 운영에서는 `False` |
| `DJANGO_ALLOWED_HOSTS` | `[]` | 허용 호스트 목록 |
| `CORS_ALLOWED_ORIGINS` | `["http://localhost:5173"]` | 프론트엔드 출처 |

### 보안 유의사항

- 현재 `DEBUG=True`, `ALLOWED_HOSTS=[]`, `SECRET_KEY` 하드코딩은 개발용 설정입니다. 공개 배포 전에는 반드시 환경 변수로 분리하고 `DEBUG=False`로 전환하세요.
- `backend/db.sqlite3`가 저장소에 커밋되어 있습니다. 테스트용 계정 데이터가 들어 있으므로 이 저장소의 DB를 그대로 공개 서비스에 사용하지 마세요. 깨끗한 DB가 필요하면 파일을 지우고 `python manage.py migrate`로 새로 만드세요. 저장소 이력에 남은 DB 파일은 별도로 이력 정리가 필요하며, 공개 이력에 포함된 계정의 비밀번호는 변경하는 것이 안전합니다.
- 아직 학습·초안 단계의 코드입니다. 운영 배포 전에는 객체 소유자 권한 검사, 인증 방식(JWT/세션) 일원화, 비밀번호 검증 정책 적용, 요청 제한(throttling) 보완이 필요합니다.
- CORS는 현재 `http://localhost:5173`만 허용합니다. 다른 출처에서 호출하려면 `CORS_ALLOWED_ORIGINS`에 추가하세요.
- `.env` 파일은 커밋하지 말고 `.gitignore`에 추가하세요.
