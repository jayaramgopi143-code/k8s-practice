# k8s-practice -- starting my own writings to learn kubernetes to use with Killercoda
# will create pod files pod.yaml, deployment.yaml
nano pod.yaml
# add the following in nono editor then press ctrl+o, enter, ctrl+x to save the file
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
# now to create the pods in kubernete cluster, we need to give command 
# to very the pod is created or not, we should run
kubectl get pods
# to know all the information about the pods then we should execute the command 
kubectl get pods -o wide
# as we are using killercoda, there it automatically creates cluster. so to run the pod we should give 
curl IPaddresss-of-the-pod.yaml (#we noticed after executing the above command)
# update is about a sample creation and deletion of pod for understanding. Now we will try to understand the users of kubernets like autohealing and scalling.
# will create the deployment.yaml now
vim deployment.yaml
# below can find the file content, but we need to copy into 'ask gemini' the text to add in file
# those codes are we can get from the kubernetes documentation, but what we need to update about how many pods/replicas should be generate/create. for below scenario we suggested to create a 1 relicaset
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
# now we will run the yaml
kubectl apply -f deployment.yaml
# As we learn, once the deployment is crated then along with deployment we can get the pod also created. By executing the following commands we can notice that:
kubectl get deploy
kubectl get pods
# to know the relocatset (rs) we should execute
kubectl get rs










