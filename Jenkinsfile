pipeline {
    agent {
        label 'windows'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                bat 'kubectl config current-context'
                bat 'kubectl get nodes'
                bat 'minikube status'
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                bat 'kubectl apply -f kubernetes/namespace-dev.yaml'
                bat 'kubectl apply -f kubernetes/namespace-prod.yaml'

                bat 'kubectl apply -f kubernetes/deployment.yaml'
                bat 'kubectl apply -f kubernetes/service.yaml'

                bat 'kubectl apply -f kubernetes/deployment-dev.yaml'
                bat 'kubectl apply -f kubernetes/service-dev.yaml'

                bat 'kubectl apply -f kubernetes/auth-deployment.yaml'
                bat 'kubectl apply -f kubernetes/auth-service.yaml'
            }
        }

        stage('Rollout Verification') {
            steps {
                bat 'kubectl rollout status deployment/taskflow-api -n taskflow-prod --timeout=120s'
                bat 'kubectl rollout status deployment/taskflow-api -n taskflow-dev --timeout=120s'
                bat 'kubectl rollout status deployment/auth-api -n taskflow-prod --timeout=120s'
            }
        }

        stage('Verify Deployment') {
            steps {
                bat 'kubectl get pods -n taskflow-prod'
                bat 'kubectl get pods -n taskflow-dev'
                bat 'kubectl get svc -n taskflow-prod'
                bat 'kubectl get svc -n taskflow-dev'
            }
        }

        stage('Verify Docker') {
            steps {
                bat 'docker version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t taskflow-api:%BUILD_NUMBER% .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker images taskflow-api'
            }
        }
    }


    post {
        success {
            echo 'Deployment berhasil'
        }

        failure {
            echo 'Deployment gagal'
        }
    }
}