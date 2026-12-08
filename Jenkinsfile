
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t ankaj2425/hello-web:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    bat 'echo %DOCKERHUB_TOKEN%| docker login -u %DOCKERHUB_USER% --password-stdin'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                bat 'docker push ankaj2425/hello-web:%BUILD_NUMBER%'
            }
        }

        stage('Deploy Container') {
            steps {
                bat 'docker pull ankaj2425/hello-web:%BUILD_NUMBER%'
                bat 'docker rm -f hello-web-deploy || ver > nul'
                bat 'docker run -d --name hello-web-deploy -p 8082:80 ankaj2425/hello-web:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
