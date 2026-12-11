
pipeline {
    agent any

    environment {
        DOCKER_USER = 'alnajoyk1'
        IMAGE_NAME = 'jenkins-k8s-demo'
        DOCKER = 'C:\\Users\\Asus\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        WSL_DISTRO = 'Ubuntu'
        WSL_USER = 'alnajoyk1'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                bat '''
                    "%DOCKER%" build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                    if errorlevel 1 exit /b 1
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
                        powershell.exe -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | & $env:DOCKER login --username $env:DOCKER_USERNAME --password-stdin"

                        if errorlevel 1 exit /b 1

                        "%DOCKER%" push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    wsl.exe -d %WSL_DISTRO% -u %WSL_USER% -- kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    wsl.exe -d %WSL_DISTRO% -u %WSL_USER% -- kubectl rollout status deployment/jenkins-demo --timeout=180s

                    if errorlevel 1 exit /b 1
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
