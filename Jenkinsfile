pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo 'Repository already checked out'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 --version'
                sh 'pip3 install -r requirements.txt'
            }
        }

        stage('Build') {
            steps {
                sh 'echo Build Successful'
            }
        }

        stage('Run') {
            steps {
                sh 'nohup python3 app.py &'
            }
        }
    }
}
