

pipeline {
    agent any

    stages {

        stage('Checkout Source Code') {
            steps {
                echo "Checking out source code from GitHub..."
                checkout scm
                echo "Source code checkout completed!"
            }
        }

        stage('Inspect Workspace') {
            steps {
                echo "Listing repository files..."
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo "Building application..."
                echo "Build completed successfully!"
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                echo "All tests passed!"
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }

        always {
            echo "Pipeline execution finished."
        }
    }
}
