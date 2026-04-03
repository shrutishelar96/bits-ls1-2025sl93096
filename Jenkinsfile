pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'echo Build Stage'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 test_calculator.py'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo Deploy Stage'
            }
        }
    }
}

