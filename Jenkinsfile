pipeline {
    agent any
    stages {
        stage('Verify tools') {
            steps {
                bat 'node --version'
                bat 'call newman --version'
            }
        }
        stage('Run API tests') {
            steps {
                bat 'call newman run restful-booker.postman_collection.json -r "cli,htmlextra" --reporter-htmlextra-export reports/api-test-report.html'
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'reports/*.html', allowEmptyArchive: true
        }
    }
}