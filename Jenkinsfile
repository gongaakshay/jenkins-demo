
pipeline {
    agent any

    environment {
        AWS_REGION = "ap-southeast-2"
        IMAGE_NAME = "test1"
        REPO_NAME = "test"
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/gongaakshay/jenkins-demo.git', branch: 'main'
            }
        }

        stage('Tag the image') {
            steps {
                script{
                    IMAGE_TAG='latest'
                }
            }
        }

        stage('Login to ECR') {
            steps {
                withAWS(region: "${env.AWS_REGION}", credentials: 'aws-creds'){
                    sh'''
                    ${ecrLogin} = aws ecr get-login-password --region ${env.AWS_region}
                    docker login --username AWS --password-stdin $ecrLogin https://094209471735.dkr.ecr.ap-southeast-2.amazonaws.com/test:latest
                    '''
                }
            }
        }
            stage("Build Docker Image"){
                steps{
                    sh '''
                    docker build -t ${env.IMAGE_NAME}:${env.IMAGE_TAG} .
                    docker tag ${env.IMAGE_NAME}:${env.IMAGE_TAG}
                    '''
                }
            }
            stage("Push to ECR"){
              steps{
                  sh '''
                  docker push 094209471735.dkr.ecr.ap-southeast-2.amazonaws.com/test:latest
                  '''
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

