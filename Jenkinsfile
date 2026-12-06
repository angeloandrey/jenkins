pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Build') {
            steps {
                sh '''
                    docker compose -f docker-compose.build.yml up \
                        --abort-on-container-exit \
                        --exit-code-from build
                '''
            }

            post {
                always {
                    sh 'docker compose -f docker-compose.build.yml down'
                }
            }
        }

        stage('Test') {
            steps {
                sh 'rm -f junit.xml'

                sh '''
                    docker compose -f docker-compose.test.yml up \
                        --abort-on-container-exit \
                        --exit-code-from test
                '''
            }

            post {
                always {
                    script {
                        try {
                            sh '''
                                docker compose -f docker-compose.test.yml cp \
                                    test:/tmp/test/junit.xml ./junit.xml
                            '''

                            junit 'junit.xml'
                        } finally {
                            sh 'docker compose -f docker-compose.test.yml down'
                        }
                    }
                }
            }
        }
    }
}
