

django-admin startproject fastapi-jwt-auth

python manage.py startapp accounts

uvicorn app.main:app --reload (to run)

Name: fastapi
Version: 0.139.0

Name: uvicorn
Version: 0.50.2

Name: SQLAlchemy
Version: 2.0.51

Name: passlib
Version: 1.7.4

Name: python-jose
Version: 3.5.0

Name: python-multipart
Version: 0.0.32

Name: python-dotenv
Version: 1.2.2

python 
3.11 
current 3.11.9

Django version
4.0 recent working 4.2

fastapi-jwt-auth/
│
├── app/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── auth.py
│   └── dependencies.py
│
├── requirements.txt
└── .env

API (aync apis, openapi, pydamic
	
Gunicorn/uvicorn asgi server
ngnix (reverse proxy, loadbalacining)
pydantic v2 (validation  n serilaisation
sqlalchemy
structurelog/loguru
opentelementry
background processing n message celery
redis(broker n cache layer
flower (celery monitoring)
rq( optional lightweight queue)
authentication n authorization azure ad  okta(SSO) rbac modal


