# Deploy local Docker image inside a vcluster
**Note**: You must be in eduVPN in order to work with vclusters

To run your docker images within your vcluster, you first need to have access to a container registry. If you don't have any preferences, you can always use the container registry of LRZ GitLab. Because every LRZ GitLab repository has the possibility to additionally act as a container registry. This feature must first be enabled in the repository via `Settings > General > Visibility, project features, permissions > Container registry`.

After that, create an access token for your repository so that you don't have to work with your own credentials. This can be done in `Settings > Access Tokens`. For the scope, you need to select `write_registry` and `read_registry`. Also select the role "Developer".

To log in to the registry, run the following command on your machine.
Enter the token name as the username and the secret as the password:
```
docker login gitlab.lrz.de:5005
```

After successfully authenticating, you can build and push images to the container registry:
```
docker build -t gitlab.lrz.de:5005/<project>/<repository> .
docker push gitlab.lrz.de:5005/<project>/<repository>
```

Now, your local docker image should be available in the container registry of LRZ GitLab.

The next step is to create a deployment, which will use the pushed image to run a container inside a pod. In order to access the container registry from inside the vcluster, you first need to add a Kubernetes Secret with your credentials. This can be done by running the following command: 

```
kubectl create secret docker-registry regcred --docker-server=<your-registry-server> --docker-username=<your-name> --docker-password=<your-pword> --docker-email=<your-email>
```

This will create the Secret `regcred` which contains authentication data to access the GitLab container registry, including your created access token.

After that, a Kubernetes deployment can be created. When specifying the image(s), the Secret with the token must be set within `imagePullSecrets`. An example deployment yaml looks like the following:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp
  labels:
    app: testapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp
  template:
    metadata:
      labels:
        app: testapp
    spec:
      containers:
      - name: testapp
        image: gitlab.lrz.de:5005/<project>/<repository>
        imagePullPolicy: Always
      imagePullSecrets:
        - name: regcred

```
This deployment will create a pod which runs the specified container from the docker registry.

You can read more about this topic [here](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/). 

###
 


# Host web service inside a vcluster
**Note**: You must be in eduVPN in order to work with vclusters

To host a web service inside your vcluster which is accessible inside the network of the university, you simply have to create a Kubernetes Service with the name `http` in the default namespace which points at your desired pod. 

An example service can look like this:

```
apiVersion: v1
kind: Service
metadata:
  name: http
spec:
  selector:
    app: testapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

This Kubernetes service targets TCP port 80 on any Pod with the label `app: testapp`.
Thus, you can access your web service via `https://<username>-<vcluster name>.lab.kube.cs.hm.edu`. 

**Note**: You can find your username in the kubeconfig in the server address for the vCluster. Alternatively, access the web service by extracting the server address for the vCluster out of the kubeconifg and replace `api` with `lab`.


# Automate deployment with vcluster + GitLab pipeline + kaniko
Coming soon...

# Create a GitLab Runner

 - Create and connect to a new vcluster [as described here](01-Getting-started#create-vcluster)
 - Go to your GitLab instance to your project or group and add a new runner. You should get a `Runner Authentication Token`, this is not the same as a `Registration Token` (see [the corresponding GitLab docs](https://docs.gitlab.com/runner/register/)). Make sure your runner is configured to pick up all jobs (that is, the checkmark "run untagged jobs" is checked).
 - Create a file on your machine called `config.yaml` with the following contents:

```
gitlabUrl: https://gitlab.lrz.de/
runnerToken: <insert token here>

rbac:
  enable: true
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods"]
      verbs: ["list", "get", "watch", "create", "delete"]
    - apiGroups: [""]
      resources: ["pods/exec"]
      verbs: ["create"]
    - apiGroups: [""]
      resources: ["pods/log"]
      verbs: ["get"]
    - apiGroups: [""]
      resources: ["pods/attach"]
      verbs: ["list", "get", "create", "delete", "update"]
    - apiGroups: [""]
      resources: ["secrets"]
      verbs: ["list", "get", "create", "delete", "update"]
    - apiGroups: [""]
      resources: ["configmaps"]
      verbs: ["list", "get", "create", "delete", "update"]
```

----

Finally, follow the instructions here: [Installing GitLab Runner using the Helm Chart](https://docs.gitlab.com/runner/install/kubernetes.html)
