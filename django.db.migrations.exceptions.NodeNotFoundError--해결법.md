1. 프로젝트 내에 모든 마이그레이션 파일 제거
- `__init__.py`를 제외한 모든것을 제거

```sh
find . -path "*/migrations/*.py" -not -name "__init__.py" -delete
find . -path "*/migrations/*.pyc" -delete
```

2. 초기화 후 스키마 생성

```sh
python manage.py makemigrations
python manage.py migrate
```