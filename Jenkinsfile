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
                bat 'kubectl cluster-info'
                bat 'kubectl get nodes'
                bat 'minikube status'
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                bat 'kubectl config current-context'
                bat 'kubectl cluster-info'
                bat 'kubectl get ns'
                bat 'kubectl apply -f kubernetes/namespace-dev.yaml --validate=false'
                bat '''
                set PATH=%PATH%;C:\\Program Files\\Kubernetes\\Minikube
                bash -c "sed -i 's/\\r$//' deploy.sh"
                bash -x deploy.sh
                '''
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