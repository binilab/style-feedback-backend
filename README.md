# Style Feedback Backend

스타일 피드백 커뮤니티의 백엔드입니다. FastAPI로 만들었고 회원가입과 로그인(JWT), 게시글, 댓글 API가 있습니다. DB는 PostgreSQL을 쓰고 SQLAlchemy와 Alembic으로 관리합니다.

## 실행

Python 3.11 이상이 필요합니다.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

docker compose up -d db
alembic upgrade head
uvicorn app.main:app --reload
```

`.env`에는 아래 값을 넣습니다. `SECRET_KEY`는 꼭 바꿔야 합니다.

```dotenv
DATABASE_URL=postgresql+psycopg://style_user:style_password@localhost:5432/style_feedback
SECRET_KEY=change-this-to-a-random-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

실행한 뒤 `http://localhost:8000/docs`에서 API를 바로 눌러볼 수 있습니다.

## API

주소 앞에 모두 `/api/v1`이 붙습니다.

| | 주소 |
| --- | --- |
| 회원가입, 로그인, 내 정보 | `/auth/signup`, `/auth/login`, `/auth/me` |
| 사용자 | `/users` |
| 게시글 | `/posts`, `/posts/{post_id}` |
| 댓글 | `/posts/{post_id}/comments`, `/comments/{comment_id}` |
| 관리자용 사용자 목록 | `/admin/users` |
| 상태 확인 | `/health` |

글과 댓글은 쓴 사람만 고치거나 지울 수 있습니다.

## 아직 안 된 것

좋아요는 모델만 만들어 두고 API에는 연결하지 않았습니다. 테스트 코드도 아직 없습니다.
