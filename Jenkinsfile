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
                AWS_SECRET_ACCESS_KEY = credentials('jenkins-aws_secret_access_key')
                AWS_DEFAULT_REGION    = 'eu-south-2'
            }
            steps {
                script {
                    echo 'deploying docker image....'

                    // Generate kubeconfig with correct cluster CA cert
                    sh '''
                        aws eks update-kubeconfig \
                          --region $AWS_DEFAULT_REGION \
                          --name demo-cluster \
                          --kubeconfig ~/.kube/config

                        kubectl get nodes
                        kubectl create deployment nginx-deployment --image=nginx
                    '''
                }
            }
        }
    }
}
