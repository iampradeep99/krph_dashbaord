pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'master', credentialsId: 'github-auth', url: 'https://github.com/iampradeep99/krph_dashbaord.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deployment step will be added later"
            }
        }
    }
}
