### Demo Project 6
### Complete CI/CD Pipeline with EKS and private DockerHub registry
<p></p>
<img src="images/9.png" width="70%" />
<p></p>
<img src="images/6.png" alt="Demo 6 Tech Stack" height="50"/>

**Technologies used:** Kubernetes, Jenkins, AWS EKS, Docker Hub, Java, Maven, Linux, Docker, Git

**Project Description:**

<details><summary>Create Deployment and Service for App deployment</summary>

    See kubernetes/deployment.yaml & kubernetes/service.yaml

</details>
<details><summary>Adjust Jenkinsfile to set environment variables with envsubst</summary>

    See Jenkinsfile

</details>
<details><summary>Install “gettext-base” tool inside Jenkins Container on DigitalOcean Server
to have envsubst available</summary>

    root@jenkins-server:~# docker exec -u 0 -it 87f383d27e9a bash
    root@87f383d27e9a:/# apt-get install gettext-base

</details>
<details><summary>Create Secret for DockerHub Registry in EKS cluster (connect to EKS
cluster if not already) and added reference to Deployment file</summary>

    kubectl create secret docker-registry my-registry-key `
    >>   --docker-server=docker.io `
    >>   --docker-username=fl1nares `
    >>   --docker-password="<yourpassword>"
    secret/my-registry-key created
    kubectl get secret
    NAME              TYPE                             DATA   AGE
    my-registry-key   kubernetes.io/dockerconfigjson   1      2m41s

add this section to deployment.yaml

    spec:
      imagePullSecrets:
        - name: my-registry-key

</details>
<details><summary>Execute Jenkins Pipeline</summary>

![img_1.png](images/img_1.png) 


</details>

