pipeline {
    agent any

    environment {
        PROJECT_NAME = 'junkins'
    }

    stages {
        stage('Clone Code') {
            steps {
                echo "Cloning repository..."
                git branch: 'main', url: 'https://github.com/Vinod733-code/junkins.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building project ${env.PROJECT_NAME}..."
                // You can add actual build commands here, e.g., `npm install`, `mvn clean install`, etc.
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // Example test command: `npm test` or `pytest`
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                // You can add deployment logic here
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check logs above.'
        }
    }
}
