### Demo Project 5
### CD - Deploy to LKE cluster from Jenkins Pipeline

<img src="images/5.png" height="50"/>

**Technologies used:** Kubernetes, Jenkins, Linode LKE, Docker, Linux

**Project Description:**

<details><summary>Create K8s clusters on LKE</summary>

![18.png](images/18.png)

</details>
<details><summary>Install Kubernetes CLI Plugin on Jenkins</summary>

![21.png](images/21.png)

</details>
<details><summary>Create Jenkins Credential with kubeconfig file</summary>

    download test-kubeconfig.yaml
    $env:KUBECONFIG = "$HOME\test-kubeconfig.yaml" #Powershell
    export KUBECONFIG=~/test-kubeconfig.yaml #bash

</details>
<details><summary>Create simple Jenkinsfile that deploys to LKE cluster</summary>

![img.png](img.png)

![20.png](images/20.png)

![19.png](images/19.png)

</details>

