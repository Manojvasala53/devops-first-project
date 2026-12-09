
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

        stage('Run Docker Container') {
            steps {
                echo 'Starting Docker Container...'
                bat 'docker run -d --name devops-website -p 8081:80 devops-static-website:v1'
            }
        }

        stage('Website Health Check') {
            steps {
                echo 'Checking Website Availability...'
                bat 'curl.exe -f http://localhost:8081'
            }
        }
    }
}
