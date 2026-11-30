
pipeline {
    agent any

    environment {
        APP_NAME = 'python-app'
    }

    parameters {
        choice(
            name: 'APP_ENV',
            choices: ['development', 'testing', 'production'],
            description: 'Application Env'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run tests or skip'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME}"
            }
        }

        stage('Test') {
            when {
                expression {
                    params.RUN_TESTS
                }
            }
            steps {
                echo "Testing ${env.APP_NAME}"
            }
        }

        stage('Deploy') {
            when {
                expression {
                    params.APP_ENV == 'production'
                }
                expression {
                    params.RUN_TESTS
                }
            }
            steps {
                echo "Deployed ${env.APP_NAME}"
            }
        }
    }

    post {
        success {
            echo "Hurray! Pipeline successful"
        }
        failure {
            echo "Pipeline failed"
        }
    }
}

