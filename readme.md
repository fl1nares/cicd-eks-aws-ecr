<h3>Demo Project 7</h3>
<h3>
<a href="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/java-maven-app/-/tree/jenkins-jobs">
Complete CI/CD Pipeline with EKS and AWS ECR
</a>
</h3>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/7.png" alt="Demo 7 Tech Stack" height="50"/>
</p>
<p><strong>Technologies used:</strong> Kubernetes, Jenkins, AWS EKS, AWS ECR, Java, Maven, Linux, Docker, Git</p>
<p><strong>Project Description:</strong></p>
<ul>
  <li>Create private AWS ECR Docker repository</li>
  <li>Adjust Jenkinsfile to build and push Docker image to AWS ECR</li>
  <li>Integrate deploying to K8s cluster in the CI/CD pipeline from AWS ECR private registry</li>
  <li>So the complete CI/CD project we build has the following configuration:
    <ul>
      <li>CI step: Increment version</li>
      <li>CI step: Build artifact for Java Maven application</li>
      <li>CI step: Build and push Docker image to AWS ECR</li>
      <li>CD step: Deploy new application version to EKS cluster</li>
      <li>CD step: Commit the version update</li>
    </ul>
  </li>
</ul>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/10.png" alt="Demo 7 Tech Stack"/>
</p>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/8.png" alt="Demo 7 Tech Stack"/>
</p>