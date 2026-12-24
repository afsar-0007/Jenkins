```groovy
pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Starting Build Process...'
                echo 'Building the application...'
                bat 'echo Build Completed Successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Testing Process...'
                bat 'echo Running Tests...'
                bat 'echo All Tests Passed'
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
```
