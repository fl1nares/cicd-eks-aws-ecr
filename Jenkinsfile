pipeline {
    agent any

    stages {
        stage('build app') {
            steps {
                script {
                    echo "building the application..."
                }
            }
        }

        stage('build image') {
            steps {
                script {
                    echo "building the docker image..."
                }
            }
        }

        stage('deploy') {
            steps {
                script {
                    echo "deploying docker image...."

                    withAWS(credentials: 'aws-eks-credentials', region: 'eu-south-2') {
                        sh '''
                            # Update kubeconfig for the demo-cluster
                            aws eks update-kubeconfig --region eu-south-2 --name demo-cluster

                            # Verify connection
                            kubectl get nodes

                            # Deploy NGINX
                            kubectl create deployment nginx-deployment --image=nginx || true
                        '''
                    }
                }
            }
        }
    }
}
