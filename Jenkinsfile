
pipeline {
    agent any

    environment {
        AWS_REGION = "ap-southeast-2"
        IMAGE_NAME = "test1"
        IMAGE-TAG = 'latest'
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
                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login --username AWS --password-stdin \ 
                    094209471735.dkr.ecr.ap-southeast-2.amazonaws.com
                    '''
                }
            }
        }
            stage("Build Docker Image"){
                steps{
                    sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    '''
                }
            }
        stage('Tag Docker Image'){
            steps{
                sh '''
                docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                094209471735.dkr.ecr.ap-southeast-2.amazonaws.com/${REPO_NAME}:${IMAGE_TAG}
                '''
            }
        }
                
            stage("Push to ECR"){
              steps{
                  sh '''
                  docker push 094209471735.dkr.ecr.ap-southeast-2.amazonaws.com/${REPO_NAME}:${IMAGE_TAG}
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

