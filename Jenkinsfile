pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Jar') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t two-number-calc:latest .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run --rm two-number-calc:latest'
            }
        }
    }
}