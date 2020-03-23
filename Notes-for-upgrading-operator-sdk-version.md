Testing versions:
* operator-sdk: 0.16.0
* golang: 1.13.6

```
operator-sdk new dataset-operator --repo github.com/example-inc/app-operator
cd dataset-operator
operator-sdk add api --api-version=com.ie.ibm.hpsys/v1alpha1 --kind=Dataset
operator-sdk add controller --api-version=com.ie.ibm.hpsys/v1alpha1 --kind=Dataset

which ./bin/openapi-gen > /dev/null || go build -o ./bin/openapi-gen k8s.io/kube-openapi/cmd/openapi-gen

mkdir hack
touch hack/boilerplate.go.txt
./bin/openapi-gen --logtostderr=true -o "" -i ./pkg/apis/com/v1alpha1/ -O zz_generated.openapi -p ./pkg/apis/com/v1alpha1 -h ./hack/boilerplate.go.txt -r "-"
```

