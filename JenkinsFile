pipeline {
    agent any

    stages {

        stage('SCM') {
            steps {
                git branch: 'main',
                    credentialsId: 'Github_credentials',
                    url: 'https://github.com/mounikadevidivi/maven-new.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        /*
        stage('Sonar Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar'
                }
            }
        }
        */
       
        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [
                    tomcat9(
                        credentialsId: 'tomcat-credentials',
                        url: 'http://54.90.78.13:8080'
                    )
                ],
                contextPath: 'maven-new-pipeline',
                war: 'target/*.war'
            }
        }
    }
}
