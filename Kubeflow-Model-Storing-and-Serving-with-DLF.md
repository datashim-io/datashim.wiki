There are few ways you can leverage DLF to assist you while working with kubeflow. 

## Requirements

You have permissions to install DLF and a namespace where you can use for kubeflow (to create TFJobs, launch Jupyter notebooks etc)
Lets assume the namespace you can use is `{my-namespace}`. Feel free to change accordingly.

## Installation using kubectl
```
git clone https://github.com/IBM/dataset-lifecycle-framework.git
cd dataset-lifecycle-framework
git checkout fixed-caching #TODO remove when branch merged
make DATASET_OPERATOR_NAMESPACE={my-namespace} NAMESPACES_TO_MONITOR={my-namespace} deployment
```

If everything worked well you should see this:
```
NAME                               READY   STATUS              RESTARTS   AGE
csi-attacher-nfsplugin-0           2/2     Running             0          78s
csi-attacher-s3-0                  1/1     Running             0          78s
csi-nodeplugin-nfsplugin-j4ljv     2/2     Running             0          78s
csi-provisioner-s3-0               1/1     Running             0          78s
csi-s3-2gwcs                       2/2     Running             0          79s
dataset-operator-76f795587-cljfm   1/1     Running             0          77s
generate-keys-q8s99                0/1     Completed           0          67s
```

We will loosely follow the example posted in [mnist_vanilla_k8s.ipynb](https://github.com/kubeflow/examples/blob/master/mnist/mnist_vanilla_k8s.ipynb)

## Build model container

There is a delta between existing distributed mnist examples and what's needed to run well as a TFJob.
We will skip the kaniko part and just build and use the Dockerfile and model.py in [examples/kubeflow](https://github.com/IBM/dataset-lifecycle-framework/tree/fixed-caching/examples/kubeflow)

```
cd examples/kubeflow
docker build -t {MY-REGISTRY}/mnist-model -f Dockerfile.model .
docker push {MY-REGISTRY}/mnist-model
```

In case you use an authenticated registry, follow the instructions in [configure-docker-credentials](https://github.com/kubeflow/examples/tree/master/mnist#configure-docker-credentials)

### Create an S3 Bucket and a dataset

If you have an existing s3 bucket you can use, please proceed with this one.
Otherwise follow the instructions in [Configure IBM COS Storage](https://render.githubusercontent.com/view/ipynb?commit=8bc13cc6fe1be1e03d6606b66bd9be17bd604b90&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f6b756265666c6f772f6578616d706c65732f386263313363633666653162653165303364363630366236366264396265313762643630346239302f6d6e6973742f6d6e6973745f69626d2e6970796e62&nwo=kubeflow%2Fexamples&path=mnist%2Fmnist_ibm.ipynb&repository_id=119894375&repository_type=Repository#Required-Services-and-Credentials)

Now we need to create a dataset to point to the newly created bucket. Create a file that looks like this:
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

### Launch a TFJob

Now we are ready to launch a tfjob in a much less verbose way since DLF takes care of mounting the dataset and providing access to the tensorflow pod:
```
apiVersion: kubeflow.org/v1
kind: TFJob
metadata:
  name: my-train
spec:
  tfReplicaSpecs:
    Ps:
      replicas: 1
      template:
        metadata:
          annotations:
            sidecar.istio.io/inject: "false"
        spec:
          serviceAccount: default-editor
          containers:
            - name: tensorflow
              command:
                - python
                - /opt/model.py
                - --tf-model-dir=/mnt/dataset/mnist
                - --tf-export-dir=/mnt/dataset/mnist/export
                - --tf-train-steps=200
                - --tf-batch-size=100
                - --tf-learning-rate=0.1
              image: yiannisgkoufas/mnist
              volumeMounts:
                - mountPath: "/mnt/dataset"
                  name: "your-dataset"
              workingDir: /opt
          volumes:
            - name: "your-dataset"
              persistentVolumeClaim:
                claimName: "your-dataset"
          restartPolicy: OnFailure
    Chief:
      replicas: 1
      template:
        metadata:
          annotations:
            sidecar.istio.io/inject: "false"
        spec:
          serviceAccount: default-editor
          containers:
            - name: tensorflow
              command:
                - python
                - /opt/model.py
                - --tf-model-dir=/mnt/dataset/mnist
                - --tf-export-dir=/mnt/dataset/mnist/export
                - --tf-train-steps=200
                - --tf-batch-size=100
                - --tf-learning-rate=0.1
              image: yiannisgkoufas/mnist
              volumeMounts:
                - mountPath: "/mnt/dataset"
                  name: "your-dataset"
              workingDir: /opt
          volumes:
            - name: "your-dataset"
              persistentVolumeClaim:
                claimName: "your-dataset"
          restartPolicy: OnFailure
    Worker:
      replicas: 1
      template:
        metadata:
          annotations:
            sidecar.istio.io/inject: "false"
        spec:
          serviceAccount: default-editor
          containers:
            - name: tensorflow
              command:
                - python
                - /opt/model.py
                - --tf-model-dir=/mnt/dataset/mnist
                - --tf-export-dir=/mnt/dataset/mnist/export
                - --tf-train-steps=200
                - --tf-batch-size=100
                - --tf-learning-rate=0.1
              image: yiannisgkoufas/mnist
              volumeMounts:
                - mountPath: "/mnt/dataset"
                  name: "your-dataset"
              workingDir: /opt
          volumes:
            - name: "your-dataset"
              persistentVolumeClaim:
                claimName: "your-dataset"
          restartPolicy: OnFailure
```
Make sure to replace `your-dataset` with the name of your dataset. Create the TFJob like that:
```
kubectl create -f tfjob.yaml -n {my-namespace}
```
You should see the job running and the model stored in the end in the remote S3 bucket.

### View the Model in Tensorboard

You can inspect the model you created and stored in the remote S3 bucket by creating the following yaml file which again leverages the Dataset created.
```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mnist-tensorboard
  name: mnist-tensorboard
spec:
  selector:
    matchLabels:
      app: mnist-tensorboard
  template:
    metadata:
      labels:
        app: mnist-tensorboard
        version: v1
    spec:
      serviceAccount: default-editor
      containers:
        - command:
            - /usr/local/bin/tensorboard
            - --logdir=/mnt/dataset/mnist
            - --port=80
          image: tensorflow/tensorflow:1.15.2-py3
          volumeMounts:
            - mountPath: "/mnt/dataset"
              name: "your-dataset"
          name: tensorboard
          ports:
            - containerPort: 80
      volumes:
        - name: "your-dataset"
          persistentVolumeClaim:
            claimName: "your-dataset"
```
Create the deployment:
```
kubectl create -f tensorboard.yaml -n {my-namespace}
```
You can expose the service and access it remotely as described here: [Tensorboard access](https://render.githubusercontent.com/view/ipynb?commit=8bc13cc6fe1be1e03d6606b66bd9be17bd604b90&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f6b756265666c6f772f6578616d706c65732f386263313363633666653162653165303364363630366236366264396265313762643630346239302f6d6e6973742f6d6e6973745f76616e696c6c615f6b38732e6970796e62&nwo=kubeflow%2Fexamples&path=mnist%2Fmnist_vanilla_k8s.ipynb&repository_id=119894375&repository_type=Repository#Deploy-Tensorboard)
