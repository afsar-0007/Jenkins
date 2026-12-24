pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Starting Build Process...'
                echo 'Building the application...'
                sh 'echo Build Completed Successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Testing Process...'
                sh 'echo Running Tests...'
                sh 'echo All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application is ready for deployment!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Executed Successfully!'
        }

        failure {
            echo 'Pipeline Failed!'
        }

        always {
            echo 'Pipeline Execution Finished.'
        }
    }
}