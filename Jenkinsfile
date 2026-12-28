
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the Flask application...'

                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the Flask application...'

                sh '''
                    .venv/bin/pytest test_app.py
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Packaging the application...'

                archiveArtifacts artifacts: 'app.py,requirements.txt,Dockerfile',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the console output.'
        }
    }
}
