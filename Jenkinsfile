
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'verseti888/flask-docker-app'
    }

    stages {
        stage('Build Python Environment') {
            steps {
                echo 'Installing Flask and pytest...'

                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test Application') {
            steps {
                echo 'Running automated tests...'

                sh '''
                    .venv/bin/pytest test_app.py
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building the Docker image...'

                sh '''
                    docker build -t $DOCKER_IMAGE:$BUILD_NUMBER .
                    docker tag $DOCKER_IMAGE:$BUILD_NUMBER $DOCKER_IMAGE:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Logging in and pushing the image...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_IMAGE:$BUILD_NUMBER
                        docker push $DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build, test, and Docker Hub push completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
