
pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                bat 'docker build -t devops-static-website:v1 .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Checking Docker Image...'
                bat 'docker images'
            }
        }
    }
}
