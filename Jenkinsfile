pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building..."
                sleep 5
                echo "Building Successful!"
            }
        }
        
        // This is the Parallel Test Stage
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo "Running Unit Tests..."
                        sleep 5
                        echo "Unit Tests Passed!"
                    }
                }
                stage('Integration Tests') {
                    steps {
                        echo "Running Integration Tests..."
                        sleep 5
                        echo "Integration Tests Passed!"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
                sleep 5
                echo "Deployment Successful!"
            }
        }
    }
}