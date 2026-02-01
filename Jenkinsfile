pipeline {
    agent any

    stages {
        stage('Install') {
            steps {
                // Installs your dependencies
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                // Runs your test suite
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                // Placeholder for your deployment command
                echo 'Deploying application...'
                // sh 'npm start' or pm2 commands would go here
            }
        }
    }
}
