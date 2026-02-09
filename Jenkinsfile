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
                echo 'Line added to test'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying automatically via Jenkinsfile!'
            }
        }
        stage('Feedback'){
            steps{
                echo 'Agile Cycle complete: Gathering feedback from users...'
                echo 'Cleaning up workspace...'
            }
        }
    }
}
