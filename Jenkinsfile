pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Ansible Deployment') {
            steps {
                sh '''
                    ansible-playbook -i ansible/inventory ansible/deploy.yml
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t abode-app:v1 .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker images abode-app:v1'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop abode-test || true
                    docker rm abode-test || true
                    docker run -d --name abode-test -p 8081:80 abode-app:v1
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
