
pipeline {
    agent any

    environment {
        DOCKER_USER = 'alnajoyk1'
        IMAGE_NAME = 'jenkins-k8s-demo'
        DOCKER = 'C:\\Users\\Asus\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                bat '''
                    "%DOCKER%" build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        "%DOCKER%" login -u "%DOCKER_USERNAME%" -p "%DOCKER_TOKEN%"

                        if errorlevel 1 exit /b 1

                        "%DOCKER%" push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}
