```
$ git checkout -b v0.0.0
$ vim Makefile # Change VERSION
$ make docker-build
$ podman login quay.io
$ make docker-push
$ make bundle
$ make manifest-package
$ make bundle-build
$ git add -p
$ git commit -m "Release v0.0.0"
$ git push
```

### After branch is merged

```
$ git checkout master
$ git pull
$ git tag v0.0.0
$ git push --tag
```