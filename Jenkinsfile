pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/nikitarani0/devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('hello-java')
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    docker.image('hello-java').run()
                }
            }
        }
    }
}
