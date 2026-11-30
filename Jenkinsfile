pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting code from GitHub'
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                echo 'Checking Python installation'
                sh 'python3 --version'
                sh 'pip3 --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python testing tools'
                sh 'python3 -m pip install --user --break-system-packages -r requirements.txt'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running Python unit tests'
                sh 'python3 -m pytest -v test_calculator.py'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL - All unit tests passed!'
        }

        failure {
            echo 'BUILD FAILED - Please check the console output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
