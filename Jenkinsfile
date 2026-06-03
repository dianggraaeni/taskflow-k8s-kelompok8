pipeline {
    agent {
        label 'windows'
    }

    environment {
        REGISTRY = 'ghcr.io'
        IMAGE_NAME = 'dianggraaeni/taskflow-api'
        PROD_NAMESPACE = 'taskflow-prod'
        DEV_NAMESPACE = 'taskflow-dev'
        DEPLOYMENT_NAME = 'taskflow-api'
        CONTAINER_NAME = 'taskflow-api'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/dianggraaeni/taskflow-k8s-kelompok8.git'
            }
        }

        stage('Prepare Image Tag') {
            steps {
                script {
                    def commitId = powershell(returnStdout: true, script: 'git rev-parse HEAD').trim()
                    env.GIT_COMMIT_SHORT = commitId.take(7)
                    env.IMAGE = "${env.REGISTRY}/${env.IMAGE_NAME}:sha-${env.GIT_COMMIT_SHORT}"
                }
            }
        }

        stage('Verify Tools') {
            steps {
                powershell 'docker version; kubectl version --client'
            }
        }

        stage('Login to GHCR') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'ghcr-credentials', usernameVariable: 'GHCR_USER', passwordVariable: 'GHCR_TOKEN')]) {
                    powershell "docker login ghcr.io -u ${env.GHCR_USER} -p ${env.GHCR_TOKEN}"
                }
            }
        }

        stage('Build & Push') {
            steps {
                powershell """
                    docker build -t ${env.IMAGE} -t "${env.REGISTRY}/${env.IMAGE_NAME}:latest" .
                    docker push ${env.IMAGE}
                    docker push "${env.REGISTRY}/${env.IMAGE_NAME}:latest"
                """
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                powershell """
                    # Kubeconfig di Windows hampir selalu ada di sini (Generic)
                    \$env:KUBECONFIG = "\$env:USERPROFILE\\.kube\\config"
                    kubectl config use-context minikube
                    
                    # Gunakan path relatif (Mencari folder kubernetes hasil checkout)
                    kubectl apply -f kubernetes/ --validate=false

                    kubectl set image deployment/${env.DEPLOYMENT_NAME} ${env.CONTAINER_NAME}=${env.IMAGE} -n ${env.PROD_NAMESPACE}
                """
            }
        }
    }

    post {
        success { echo 'CI/CD Berhasil!' }
        failure { echo 'CI/CD Gagal!' }
    }
}