#!/usr/bin/env groovy

pipeline {
    agent any

    environment {
        CLUSTER_NAME = "demo-cluster"
        AWS_REGION   = "eu-south-2"
        KUBECONFIG   = "/tmp/.kube/config"
    }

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
            }
            steps {
                withAWS(region: "${AWS_REGION}", credentials: 'aws-credentials') {
                    sh '''
                        echo ">>> Creating kubeconfig..."
                        mkdir -p /tmp/.kube
                        aws eks update-kubeconfig \
                          --region ${AWS_REGION} \
                          --name ${CLUSTER_NAME} \
                          --kubeconfig ${KUBECONFIG}

                        echo ">>> Testing cluster connectivity..."
                        kubectl --kubeconfig=${KUBECONFIG} get nodes

                        echo ">>> Deploying docker image..."
                        kubectl --kubeconfig=${KUBECONFIG} create deployment nginx-deployment --image=nginx || true
                        kubectl --kubeconfig=${KUBECONFIG} get deployments
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -f /tmp/.kube/config || true'
        }
    }
}
