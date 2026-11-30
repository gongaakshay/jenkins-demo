
pipeline {
    agent any

    environment {
        APP_NAME = 'python-app'
    }
    stages {
        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo "Testing ${env.APP_NAME}"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deployed ${env.APP_NAME}"
            }
        }
    }

    post {
        success {
            echo "Hurraay! Pipeline successful"
        }
        failure {
            echo "Shit! Pipeline failed"
        }
    }
}

