pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = "preetham125/jenkins-docker"
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Application Build') {
            steps {
                echo 'Building Java application...'
                bat 'mvn clean package'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Image Tagging') {
            steps {
                echo 'Tagging Docker image...'
                bat 'docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Logging in to Docker Hub...
                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"
                        if errorlevel 1 exit /b 1

                        echo.
                        echo Pushing build-number image...
                        docker push %DOCKER_IMAGE%:%IMAGE_TAG%
                        if errorlevel 1 (
                            echo Build-number image push failed!
                            docker logout
                            exit /b 1
                        )

                        echo.
                        echo Pushing latest image...
                        docker push %DOCKER_IMAGE%:latest
                        if errorlevel 1 (
                            echo Latest image push failed!
                            docker logout
                            exit /b 1
                        )

                        echo.
                        echo Both images pushed successfully!
                        docker logout
                        exit /b 0
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
```[cite: 1, 5]

### Next Step
Commit and push this updated `Jenkinsfile` to GitHub, then click **Build Now** in Jenkins. Just make sure your credential in **Manage Jenkins → Credentials** has the exact ID **`dockerhub-creds`** (since you changed it from `dockerhub-credentials`).
