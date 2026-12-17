pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting Vehicle Service Management source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Vehicle Service Management Docker Image'

                bat 'docker build -t vehicle-service-app:%BUILD_NUMBER% -t vehicle-service-app:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying Vehicle Service Management Website'

                bat 'docker rm -f vehicle-service || exit /b 0'

                bat 'docker run -d -p 8081:80 --name vehicle-service vehicle-service-app:latest'
            }
        }

        stage('Test Website') {
            steps {
                echo 'Testing Vehicle Service Management Website'

                bat 'powershell -NoProfile -Command "Invoke-WebRequest http://localhost:8081 -UseBasicParsing | Select-Object -ExpandProperty StatusCode"'
            }
        }

        stage('Selenium Automated Testing') {
            steps {
                echo 'Running Selenium Automated Tests'

                bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -u tests\\test_website.py'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {

                    bat '''
                    powershell -NoProfile -Command "$env:DOCKERHUB_PASS | docker login --username $env:DOCKERHUB_USER --password-stdin"

                    docker tag vehicle-service-app:%BUILD_NUMBER% nandisha789/vehicle-service-app:%BUILD_NUMBER%

                    docker tag vehicle-service-app:latest nandisha789/vehicle-service-app:latest

                    docker push nandisha789/vehicle-service-app:%BUILD_NUMBER%

                    docker push nandisha789/vehicle-service-app:latest

                    docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Vehicle Service Management CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'Vehicle Service Management CI/CD Pipeline Failed!'
        }
    }
}
