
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
                echo 'Building Python application'
                sh 'python3 --version'
                sh 'test -f app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application files'
                sh 'test -f requirements.txt'
                sh 'python3 -m py_compile app.py'
                echo 'Tests passed successfully'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'app.py,requirements.txt,Dockerfile',
                                 fingerprint: true
            }
        }
    }
}

