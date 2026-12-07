
pipeline {
    agent any

    tools {
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }

    stages {
        stage('Initialize') {
            steps {
                echo 'Initializing pipeline...'
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/spring-projects/spring-petclinic.git'
            }
        }

        stage('Build') {
            steps {
                bat '.\\mvnw.cmd clean package'
            }
        }

        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }

            post {
                always {
                    junit 'target\\surefire-reports\\*.xml'
                }
            }
        }
    }
}
