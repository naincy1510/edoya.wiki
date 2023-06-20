1) Update the image name in the deployment manifest.
2) Run the following command to update the deployment:
          kubectl apply -f deployment.yaml
3) Kubernetes will create new pods with the new image, and then gradually replace the old pods with the new ones.
4) Once the update is complete, all of the pods will be running the new image.
5) Example of a deployment manifest:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
 
6) The deployment is named my-app and it has a single replica. The container in the pod is named my-app and it has the image my-app:latest.
7) To update the image, you would simply change the image name in the deployment manifest to the new image name. For example, to update the image to my-app:1.2.3, you would change the line in the manifest that says image: my-app:latest to image: my-app:1.2.3.
