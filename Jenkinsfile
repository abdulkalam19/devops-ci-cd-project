pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/abdulkalam19/devops-ci-cd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-webapp .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d -p 8081:80 devops-webapp'
            }
        }
    }
}

