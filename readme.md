<h3>
  <a href="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/dockerhub-ci-cd">
    Complete CI/CD Pipeline with EKS and private DockerHub registry
  </a>
</h3>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/6.png" alt="Demo 6 Tech Stack" height="50"/>
</p>
<p><strong>Technologies used:</strong> Kubernetes, Jenkins, AWS EKS, Docker Hub, Java, Maven, Linux, Docker, Git</p>
<p><strong>Project Description:</strong></p>
<ul>
  <li>Write K8s manifest files for Deployment and Service configuration</li>
  <li>Integrate deploy step in the CI/CD pipeline to deploy multi build application image from DockerHub private registry to the EKS cluster</li>
  <li>So the complete CI/CD project we build has the following configuration:
    <ul>
      <li>CI step: Increment version</li>
      <li>CI step: Build artifact for Java Maven application</li>
      <li>CI step: Build and push Docker image to DockerHub</li>
      <li>CD step: Deploy new application version to EKS cluster</li>
      <li>CD step: Commit the version update</li>
    </ul>
  </li>
</ul>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/9.png" alt="Demo 7 Tech Stack"/>
</p>
<p>
  <img src="https://gitlab.com/fran_linares-twn-devops-bootcamp/11-eks/eks-exercises/-/raw/master/images/8.png" alt="Demo 7 Tech Stack"/>
</p>