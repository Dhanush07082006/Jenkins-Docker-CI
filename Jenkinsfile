
pipeline {
    agent any

    environment {
        DOCKER_EXE = "C:/Users/hithe_20kpkg8/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
        DOCKERHUB_USERNAME = "dhanushakumar007"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:/Users/hithe_20kpkg8/AppData/Local/Python/pythoncore-3.14-64/python.exe" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER_EXE%" build -t %DOCKERHUB_USERNAME%/%IMAGE_NAME%:%BUILD_NUMBER% -t %DOCKERHUB_USERNAME%/%IMAGE_NAME%:latest .'
            }
        }

        stage('4. Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {

                    bat 'echo %DH_TOKEN%| "%DOCKER_EXE%" login -u %DH_USER% --password-stdin'

                    bat '"%DOCKER_EXE%" push %DOCKERHUB_USERNAME%/%IMAGE_NAME%:%BUILD_NUMBER%'

                    bat '"%DOCKER_EXE%" push %DOCKERHUB_USERNAME%/%IMAGE_NAME%:latest'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS! Docker image pushed to Docker Hub.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
