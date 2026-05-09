pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SuryaRao13/8.2CDevSecOps.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Run Tests') {
            steps {
                sh 'npm test || true'
            }
            post {
                always {
                    emailext(
                        subject: "Run Tests Stage - ${currentBuild.currentResult} - Build #${env.BUILD_NUMBER}",
                        body: """The Run Tests stage has completed.

Status: ${currentBuild.currentResult}
Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

The full Jenkins build log is attached.""",
                        to: 'your.email@gmail.com',
                        attachLog: true,
                        mimeType: 'text/plain'
                    )
                }
            }
        }
        stage('Generate Coverage Report') {
            steps {
                sh 'npm run coverage || true'
            }
        }
        stage('NPM Audit (Security Scan)') {
            steps {
                sh 'npm audit || true'
            }
            post {
                always {
                    emailext(
                        subject: "Security Scan Stage - ${currentBuild.currentResult} - Build #${env.BUILD_NUMBER}",
                        body: """The NPM Audit (Security Scan) stage has completed.

Status: ${currentBuild.currentResult}
Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

The full Jenkins build log with vulnerability findings is attached.""",
                        to: 'suryarao7788@gmail.com',
                        attachLog: true,
                        mimeType: 'text/plain'
                    )
                }
            }
        }
    }
}
