pipeline{
    agent any
    stages{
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
}
