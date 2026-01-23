pipeline {
    agent any

    triggers {
        githubPush()   
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/Sara-aittalebali23/akito-sama-cargo-tracker.git'
            }
        }
// test de webhook
        stage('Build & Test with Coverage') {
            steps {
                bat 'mvn clean verify'
            }
        }

        // stage('SonarQube Analysis') {
        //     environment {
        //         SONAR_TOKEN = credentials('sonar-token-id')
        //     }
        //     steps {
        //         withSonarQubeEnv('SonarQube Local') {
        //             bat """
        //                 mvn sonar:sonar ^
        //                 -Dsonar.projectKey=cargo-tracker ^
        //                 -Dsonar.projectName="Cargo Tracker" ^
        //                 -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml ^
        //                 -Dsonar.host.url=http://localhost:9000 ^
        //                 -Dsonar.token=%SONAR_TOKEN%
        //             """
        //         }
        //     }
        // }
    }
//
// this to check if everything still working 
    post {
        success {
            echo 'Build et analyse terminés avec succès !'
        }
        failure {
            echo 'Échec du build ou des tests.'
        }
    }
}
