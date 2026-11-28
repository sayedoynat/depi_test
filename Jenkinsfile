pipeline {
    agent {
        label 'docker'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t sayedoynat/react-project -f dockerfile.dev .'
                }
            }
        }

        stage('Test Docker Image') {
            steps {
                script {
                    sh 'docker run --rm -e CI=true sayedoynat/react-project npm run test'
                }
            }
        }
    }
}