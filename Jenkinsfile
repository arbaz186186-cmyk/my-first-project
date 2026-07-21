pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mywebsite:v2 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop mywebsite-container || true'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh 'docker rm mywebsite-container || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d --name mywebsite-container -p 8080:80 mywebsite:v2'
            }
        }

    }
}
