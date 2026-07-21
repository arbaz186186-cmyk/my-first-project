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

    }
}
