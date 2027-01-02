pipeline{
    agent any
    stages{
        stage('checkout'){
            steps{
            checkout scm
            }
        }
        stage('Build docker'){
            steps{
                sh 'docker build -t flask-app .'
            }
        }
        stage('Run docker image'){
            steps{
                sh 'docker run -d -p 5002:5000 --name flask-container flask-app'
            }
        }
    }
    post{
        success{
            echo 'its done'
        }
        failure{
            echo 'not done'
        }
    }
}
