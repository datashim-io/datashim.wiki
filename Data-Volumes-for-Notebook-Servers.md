We will show how you can use DLF to provision Data Volumes for your notebook servers. This would be helpful in the cases your training data are stored in S3 Buckets.

## Requirements

You have access to the kubeflow dashboard and you have DLF installed.

Make sure you first follow the guide for [Installation](https://github.com/IBM/dataset-lifecycle-framework/wiki/Installation)

## Create a Dataset for the S3 Bucket

In this guide, we assume that your data are already stored in a remote s3 bucket.
Let's assume that you will launch your notebook server on the namespace `{my-namespace}`

```
apiVersion: com.ie.ibm.hpsys/v1alpha1
kind: Dataset
metadata:
  name: your-dataset
spec:
  local:
    type: "COS"
    accessKeyID: "access_key_id"
    secretAccessKey: "secret_access_key"
    endpoint: "https://YOUR_ENDPOINT"
    bucket: "YOUR_BUCKET"
    region: "" #it can be empty
```
Now just execute:
```
kubectl create -f my-dataset.yaml -n {my-namespace}
```