pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE":/app \
                      -w /app \
                      node:18-buster-slim \
                      npm install
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE":/app \
                      -w /app \
                      -e CI=true \
                      node:18-buster-slim \
                      sh ./jenkins/scripts/test.sh
                '''
            }
        }
        stage('Manual Approval') {
            steps {
                input message: 'Do you want to deploy?'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker run --rm -t \
                      -p 3000:3000 \
                      -v "$WORKSPACE":/app \
                      -w /app \
                      -e CI=true \
                      -e NODE_OPTIONS=--openssl-legacy-provider \
                      node:18-buster-slim \
                      sh -c ./jenkins/scripts/deliver.sh && sleep 60 && ./jenkins/scripts/kill.sh
                '''
            }
        }
    }
}