pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/vickypatil2465/SimpleWebApp.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application...'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                cp index.html /var/www/html/
                '''
            }
        }
    }
}
