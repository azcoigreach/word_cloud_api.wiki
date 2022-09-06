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
## Docker
```
docker-compose -f docker-compose-dev.yml up -d
```

## API Documentation
```
http://<host-ip:port>/docs
```