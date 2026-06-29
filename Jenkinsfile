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
                bat 'docker build -t my-website .'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker rm -f my-website || exit 0'
                bat 'docker run -d --name my-website -p 8080:80 my-website'
            }
        }
    }
}