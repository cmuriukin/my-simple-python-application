pipeline {
    parameters {
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Add tag for your image')
        string(name: 'IMAGE_NAME', defaultValue: 'simple_image_name', description: 'Add image name for your docker image')
    }
    environment {
        REPO = 'cmuriukin/class_28_repo'
    }
    
    //agent any
    agent {
        label 'ec2-node'
    }


    stages {
        stage('Checkout Git Repository') {
            steps {
                git branch: 'feature-class_28', url: 'https://github.com/cmuriukin/my-simple-python-application.git'
            }
        }
        stage('Build Docker image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }
        stage('Scan Docker Image') {
            steps {
                sh 'trivy image $IMAGE_NAME:$IMAGE_TAG'
                //sh 'trivy image --exit-code 1 --severity CRITICAL,HIGH $IMAGE_NAME:$IMAGE_TAG'
            }
        }
        stage('Tag Docker Image') {
            steps {
                sh 'docker tag $IMAGE_NAME:$IMAGE_TAG $REPO:$IMAGE_TAG'
                sh 'docker tag $IMAGE_NAME:$IMAGE_TAG $REPO:$BUILD_NUMBER'
            }
        }
        stage('Docker push Image dockerhub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker_jenkins_pat', passwordVariable: 'DOCKER_HUB_PASSWORD', usernameVariable: 'DOCKER_HUB_USER')]) {
                    sh 'echo $DOCKER_HUB_PASSWORD | docker login -u $DOCKER_HUB_USER --password-stdin'
                    sh 'docker push $REPO:$IMAGE_TAG'
                    sh 'docker push $REPO:$BUILD_NUMBER'
                }
            }
        }
    }
//communication - Read about Jenkins integration with Slack
    post {
      success {
        slackSend channel: 'class_28_docker_ci',
        color: 'good',
        message: "Docker Build Id $BUILD_NUMBER was built and published Successfully",
        tokenCredentialId: 'class_28_slack_jenkins_cred'
      }
      failure {
        slackSend channel: 'class_28_docker_ci',
        color: 'danger',
        message: "Docker Build Id $BUILD_NUMBER Failed",
        tokenCredentialId: 'class_28_slack_jenkins_cred'
      }
    }
}
