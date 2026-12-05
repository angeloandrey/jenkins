pipeline {
    agent none

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:24.14.1'
                }
            }

            steps {
                sh 'hostname'
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Test') {
            agent {
                docker {
                    image 'node:24.14.1'
                }
            }

            steps {
                sh 'hostname'
                sh 'npm ci'
                sh 'npm test'
            }

            post {
                always {
                    junit 'junit.xml'
                }
            }
        }
    }
}
