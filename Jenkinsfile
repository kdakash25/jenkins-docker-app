pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-docker-app"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/kdakash25/jenkins-docker-app.git'
            }
        }

        stage('Build App') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop myapp || true
                docker rm myapp || true
                docker run -d -p 3000:3000 --name myapp $IMAGE_NAME
                '''
            }
        }
    }
}