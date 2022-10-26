# Deploy local Docker image inside vcluster
To run your docker images within your vcluster, you first need to have access to a container registry. If you don't have any preferences, you can always use the container registry of LRZ GitLab. Because every GitLab repository has the possibility to additionally act as a container registry. This feature must first be enabled in a repository via `Settings > General > Visibility, project features, permissions > Container registry`.

To log in to the registry, run the following command on your machine:
```
docker login gitlab.lrz.de:5005
```

After successfully authenticating, you can build and push images to the image registry:
```
docker build -t gitlab.lrz.de:5005/<project>/<repository> .
docker push gitlab.lrz.de:5005/<project>/<repository>
```

Now, your local docker image should be available in the image registry of GitLab LRZ.

The next step is to create a deployment, which will use the pushed image to run a container inside a pod. In order to access the image registry from inside the vcluster, you first need to add a Kubernetes Secret 


###
 


# Host web service
1. To host a web service, you first need to deploy your application to kubernetes 