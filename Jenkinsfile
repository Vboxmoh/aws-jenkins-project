pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                echo 'Running build commands'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                echo 'All tests passed successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                echo 'Application deployed successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}