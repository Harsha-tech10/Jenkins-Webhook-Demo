pipeline {

    agent any

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests'
                echo 'All tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application'
                echo 'Deployment completed'
            }
        }
    }

    post {

        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}