pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Python application...'
                bat 'python --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Python application...'
                bat 'python app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Python application...'
                echo 'Deployment completed successfully!'
            }
        }
    }
}
