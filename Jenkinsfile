pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "Building the project..."
                bat 'dir' // Windows equivalent of 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo "Running tests..."
                // Add Windows-compatible test commands here
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying..."
                // Add Windows-compatible deploy commands here
            }
        }
    }
}
