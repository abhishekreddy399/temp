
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
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                sh 'test -f index.html && echo "HTML file found successfully"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application is ready for deployment'
            }
        }
    }
}
