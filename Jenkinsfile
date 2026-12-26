pipeline {
    agent any
    environment {
        IMAGE_NAME='amadou11/jenkins-main'
        IMAGE_TAGE='$BUILD_NUMBER'
    }

    stages {
        stage('docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('docker Login & Push') {
            steps {
                echo 'Hello World'
            }
        }
    }
}
