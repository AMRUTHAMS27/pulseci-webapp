// PulseCI Pipeline Definition — pulseci-webapp (main branch)
// Language: Node.js | Priority: HIGH (main branch = +30)

pipeline {
    agent { label 'node' }

    environment {
        NODE_ENV = 'production'
        APP_PORT = '3000'
    }

    stages {
        stage('Init') {
            steps {
                echo 'Installing Node.js dependencies...'
                sh 'npm install'
                sh 'npm audit --audit-level=high'
            }
        }

        stage('Build') {
            steps {
                echo 'Building production bundle...'
                sh 'npm run build'
                sh 'ls -lh dist/'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit + integration tests...'
                sh 'npm test -- --ci --coverage'
                sh 'npm run lint'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                }
            }
        }

        stage('Deploy') {
            when { branch 'main' }
            steps {
                echo 'Deploying to production environment...'
                sh 'npm run deploy'
                sh 'curl -f http://localhost:3000/health || exit 1'
            }
        }
    }

    post {
        success {
            echo '✅ webapp pipeline completed successfully.'
        }
        failure {
            echo '❌ webapp pipeline FAILED. Check logs above.'
        }
    }
}
