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


## API Documentation
```
http://<host-ip:port>/docs
or
http://<host-ip:port>/redoc
```