
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Todo application'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t todo-app:latest .'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking Django application'
                sh 'docker run --rm todo-app:latest python manage.py check'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Todo application'

                sh '''
                    docker rm -f todo-app || true

                    docker run -d \
                    --name todo-app \
                    --restart unless-stopped \
                    -p 8001:8001 \
                    todo-app:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
                echo 'Todo application deployment completed'
            }
        }
    }
}
