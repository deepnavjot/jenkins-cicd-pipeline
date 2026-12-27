
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Starting source code checkout..."
                echo "GitHub repository connected"
            }
        }

        stage('Build') {
            steps {
                echo "Building the application..."
                echo "Build completed successfully"
            }
        }

        stage('Test') {
            steps {
                echo "Running automated tests..."
                echo "All tests passed"
            }
        }
    }

    post {
        success {
            echo "CI Pipeline completed successfully!"
        }

        always {
            echo "Pipeline execution finished."
        }
    }
}
