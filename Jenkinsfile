pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                bat 'docker build -t ecommerce-app:%BUILD_NUMBER% -t ecommerce-app:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying E-Commerce Website'

                bat 'docker rm -f ecommerce || exit /b 0'

                bat 'docker run -d -p 8081:80 --name ecommerce ecommerce-app:latest'
            }
        }

        stage('Test Website') {
            steps {
                echo 'Testing E-Commerce Website'

                bat 'powershell -NoProfile -Command "Invoke-WebRequest http://localhost:8081 -UseBasicParsing | Select-Object -ExpandProperty StatusCode"'
            }
        }
stage('Selenium Automated Testing') {
    steps {
        echo 'Running Selenium automated tests'
        bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python311\\python.exe" -u tests\\test_website.py'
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

                    docker tag ecommerce-app:%BUILD_NUMBER% nandisha789/ecommerce-app:%BUILD_NUMBER%

                    docker tag ecommerce-app:latest nandisha789/ecommerce-app:latest

                    docker push nandisha789/ecommerce-app:%BUILD_NUMBER%

                    docker push nandisha789/ecommerce-app:latest

                    docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'E-Commerce CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'E-Commerce CI/CD Pipeline Failed!'
        }
    }
}
