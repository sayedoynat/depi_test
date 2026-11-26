pipline{
    agent {
        label 'docker'
    }
    stages{
        stage('Build Docker Image'){
            steps{
            sh 'docker build -t sayedoynat/react-project -f dockerfile.dev .'

            }
        }
        stage('Test Docker Image'){
            steps{
                sh ' docker run -e CI=true sayedoynat/react-project npm run test'
            }
        }

    }
}