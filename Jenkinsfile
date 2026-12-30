
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t my-html-app:v1 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Starting Docker container'

                sh 'docker rm -f my-html-container || true'

                sh 'docker run -d --name my-html-container -p 8081:80 my-html-app:v1'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                echo 'Docker application deployed successfully'
            }
        }
    }
}
