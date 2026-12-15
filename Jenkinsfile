
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'python --version'
                bat 'python -m pip --version'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat 'docker --version'
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Docker image built and pushed!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "ERROR: Jenkins pipeline failed!"
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
