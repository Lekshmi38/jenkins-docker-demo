pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t my-website .'
            }
        }

        stage('Run') {
            steps {
                sh 'docker rm -f my-website || true'
                sh 'docker run -d --name my-website -p 8081:80 my-website'
            }
        }
    }
}