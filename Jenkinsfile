#!/usr/bin/env groovy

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
                withCredentials([
                    string(credentialsId: 'jenkins_aws_access_key_id', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'jenkins-aws_secret_access_key', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                    withEnv(["AWS_DEFAULT_REGION=eu-south-2"]) {
                        script {
                            echo 'deploying docker image...'

                            // Configure kubeconfig for this build
                            sh '''
                              mkdir -p /tmp/.kube
                              aws eks update-kubeconfig \
                                --region eu-south-2 \
                                --name demo-cluster \
                                --kubeconfig /tmp/.kube/config
                            '''

                            // Use kubeconfig just for this job
                            withEnv(["KUBECONFIG=/tmp/.kube/config"]) {
                                sh 'kubectl get nodes'
                                sh 'kubectl create deployment nginx-deployment --image=nginx || echo "deployment may already exist"'
                            }

                            // Clean up kubeconfig after build
                            sh 'rm -f /tmp/.kube/config'
                        }
                    }
                }
            }
        }
    }
}
