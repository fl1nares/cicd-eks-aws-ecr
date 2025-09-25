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
            environment {
                AWS_ACCESS_KEY_ID     = credentials('jenkins_aws_access_key_id')
                AWS_SECRET_ACCESS_KEY = credentials('jenkins-aws-secret_access_key')
                AWS_DEFAULT_REGION    = 'eu-south-2'
            }
            steps {
                script {
                    echo "deploying docker image...."
                }
                sh '''
                    # Configure kubeconfig for EKS
                    aws eks update-kubeconfig \
                      --region $AWS_DEFAULT_REGION \
                      --name demo-cluster \
                      --kubeconfig /var/jenkins_home/.kube/config

                    # Verify cluster connection
                    kubectl get nodes

                    # Deploy NGINX
                    kubectl create deployment nginx-deployment --image=nginx || true
                '''
            }
        }
    }
}
