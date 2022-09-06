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

***

## Docker
# Deploy Development Environment
```
docker-compose -f docker-compose-dev.yml up -d
```
# Setup Postgres
From inside word_cloud_api_app_1 container
```
alembic upgrade head
```
# Build wordcloud python
```
python setup.py build_ext --inplace
```

# Set Environment
Update docker-compose or create .env file

Generate new SECRET_KEY
```
openssl rand -base64 32
```

Check current environment variables
```
printenv
```

***

## API Documentation
```
http://<host-ip:port>/docs
```