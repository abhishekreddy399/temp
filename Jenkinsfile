
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building HTML application'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                bat 'if exist index.html (echo HTML file found) else (exit /b 1)'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application is ready for deployment'
            }
        }
    }
}
