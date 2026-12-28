
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building the Flask application...'
                sh 'python3 -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the Flask application...'
                sh 'python3 -m pytest test_app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                sh '''
                    mkdir -p deployment
                    cp app.py requirements.txt deployment/
                '''
                archiveArtifacts artifacts: 'deployment/*',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please review the logs.'
        }
    }
}
