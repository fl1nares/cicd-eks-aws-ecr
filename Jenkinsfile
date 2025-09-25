pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = "eu-south-2"
    }

    stages {
        stage('Configure kubeconfig') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-eks-credentials'
                ]]) {
                    sh '''
                        mkdir -p $WORKSPACE/.kube
                        aws eks update-kubeconfig \
                          --region $AWS_DEFAULT_REGION \
                          --name demo-cluster \
                          --kubeconfig $WORKSPACE/.kube/config
                        export KUBECONFIG=$WORKSPACE/.kube/config
                        kubectl get nodes
                    '''
                }
            }
        }

        stage('Deploy Nginx') {
            steps {
                sh '''
                    export KUBECONFIG=$WORKSPACE/.kube/config
                    kubectl create deployment nginx-deployment --image=nginx || true
                    kubectl get deployments
                '''
            }
        }
    }
}
