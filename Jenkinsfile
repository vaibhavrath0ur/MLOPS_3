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
		bat 'python app.py'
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
		echo 'Building Docker image'
		bat 'docker build -t myapp:latest .'
		
		echo 'Removing old container if it exists'
		bat 'docker rm python-app 2>NUL || exit /b 0'
		
		echo 'Running Docker container'
		bat 'docker run -d --name python-app -p 5000:5000 myapp:latest'

                echo 'Docker deployment completed successfully!'
            }
        }
    }
}
