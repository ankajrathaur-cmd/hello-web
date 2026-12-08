pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t hello-web:%BUILD_NUMBER% .'
            }
        }

        stage('List Image') {
            steps {
                bat 'docker images hello-web'
            }
        }
    }

    post {
        success {
            echo 'Docker image built successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}