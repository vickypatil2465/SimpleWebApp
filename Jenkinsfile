pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vickypatil2465/SimpleWebApp.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application...'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                if not exist "D:\\MuPractical\\SimpleWebApp" mkdir "D:\\MuPractical\\SimpleWebApp"
                copy /Y index.html "D:\\MuPractical\\SimpleWebApp\\"
                '''
            }
        }

        stage('Start HTTP Server') {
            steps {
                bat '''
                cd /d "D:\\MuPractical\\SimpleWebApp"
                start /B python -m http.server 8080
                '''
            }
        }
    }
}