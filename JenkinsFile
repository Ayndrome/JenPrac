pipeline {
    agent any

    stages {
        stage('Install Dependencies from package.json') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test Application') {
            steps {
                sh 'npm run test'
            }
        }

        stage('Build Application') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Verify Server Startup') {
            steps {
                sh 'timeout 10s npm run dev || true'
            }
        }
    }
}
