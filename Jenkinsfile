pipeline {
    agent any
    stages {
        stage('Fetch Code') {
            steps {
                echo 'Successfully pulled Jenkinsfile from GitHub!'
            }
        }
        stage('Build') {
            steps {
                echo 'Building from Repository...'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Tests from Repository...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying automatically via Jenkinsfile!'
            }
        }
    }
}
