pipeline {
    agent any
    stages {
        stage('Install Newman') {
            steps {
                bat 'npm install --no-save newman newman-reporter-htmlextra'
            }
        }
        stage('Run API tests') {
            steps {
                bat 'npx newman run restful-booker.postman_collection.json -r "cli,htmlextra" --reporter-htmlextra-export reports/api-test-report.html'
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'reports/*.html', allowEmptyArchive: true
        }
    }
}
