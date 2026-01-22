pipeline {
    agent any // Specifies that the pipeline can run on any available agent

    stages {
        
        stage('plan'){
            steps{
                echo "planning of the application"
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...' // echo is a built-in Pipeline step
                // Add your build commands here, e.g., sh 'make build' or bat 'msbuild.bat'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Add your test commands here, e.g., sh 'make check'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                // Add your deployment commands here
            }
        }
    }
}
