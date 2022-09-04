## Build
```
pip install -r requirements.txt -r requirements-api.txt
python setup.py build_ext --inplace
```
**Note:** Building for Windows will require a C++ compiler.


## Install word_cloud
```
pip install . --use-feature=in-tree-build
```

## Install API
```
pip install -r requirements-api.txt
```
Set environment variables in OS or with `.env` file in root
```
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_PASSWORD=pass123
DATABASE_NAME=postgres
DATABASE_USERNAME=postgres
SECRET_KEY=87d3ef55441b593dbb9b0bebbafce3ab1afa73dbf54a02fb8a3ebb109a6ab646
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```
Configure SQL database for users
```
alembic upgrade head
```
From ./word_cloud directory
```
uvicorn api.main:app --host 0.0.0.0 --port 8080 --reload
```
Generate Oauth2 Key
```
openssl rand -hex 32
```
## API Documentation
```
http://<host-ip:port>/docs
or
http://<host-ip:port>/redoc
```