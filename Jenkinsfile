pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'anjali1236/perfume-web'
        KUBECONFIG = "${env.USERPROFILE}\\.kube\\config"  // Windows kube config
    }
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', 
                    url: 'https://github.com/Anjali12306/perfume_web.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    bat "docker build -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'docker-hub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )]) {
                        bat "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin"
                        bat "docker push ${DOCKER_IMAGE}:latest"
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Make sure we're inside the Jenkins workspace
                    dir("${env.WORKSPACE}") {
                        bat "kubectl apply -f k8s/deployment.yaml --validate=false"
                        bat "kubectl rollout status deployment/perfume-web --timeout=2m"
                    }
                }
            }
        }
    }
}
