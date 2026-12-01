
pipeline {
    agent any

    environment {
        IMAGE_NAME = "gongaakshay71/jenkins-demo"
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/gongaakshay/jenkins-demo.git', branch: 'main'
            }
        }

        stage('Build docker image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]){
                sh 'echo "${DOCKER_PASS}" | docker login -u ${DOCKER_USER} --password-stdin'
                sh 'docker push ${IMAGE_NAME}:latest'
                sh 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo "Hurray! Pipeline successful"
        }
        failure {
            echo "Shit! Pipeline failed"
        }
    }
}

