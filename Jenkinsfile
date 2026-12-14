pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }

    environment {
        DOCKER_REPO = 'nagasiri06/jenkins-practice'
        PATH = "C:\\Users\\user\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                checkout scm
            }
        }
        stage('Static Verification') {
            steps {
                bat 'mvn validate'
            }
        }
        stage('Compilation & Automated Testing') {
            steps {
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Docker Image Build') {
            steps {
                bat 'docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }
        stage('Docker Image Tag') {
            steps {
                bat 'docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                    @echo off
                    powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"
                    if errorlevel 1 exit /b 1
                    docker push %DOCKER_REPO%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1
                    docker push %DOCKER_REPO%:latest
                    if errorlevel 1 exit /b 1
                    docker logout
                    '''
                }
            }
        }
    }
}