## Build
```
pip install -r requirements.txt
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
Setup SQL database for users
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