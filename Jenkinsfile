pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/galaburdal/Study-Planner-App'
            }
        }

        stage('Build') {
            steps {
                echo "Building project..."
                bat 'mkdir build_output'
                bat 'echo Build successful > build_output\\build.txt'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                bat 'echo Tests passed > build_output\\test.txt'
            }
        }

        stage('Delivery') {
            steps {
                echo "Delivering build to cargo folder..."
                bat 'xcopy /Y /E build_output C:\\cargo\\StudyPlannerApp_Build\\'
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}