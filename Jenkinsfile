pipeline {
    agent any
    environment {
        IMAGE_NAME="amadou11/jenkins-main"
        IMAGE_TAG="$BUILD_NUMBER"
    }

    stages {
        stage('docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('docker Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub2', passwordVariable: 'pswd', usernameVariable: 'usname')]) {
                    sh 'echo ${password} | docker login -u ${username} --password-stdin'
                }
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                sh 'docker logout'
            }
        }
    }
}
