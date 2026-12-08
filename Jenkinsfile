pipeline {
    agent any
    stages {
        stage('Clonage') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-token',
                    url: 'https://github.com/fadouajaouhari/mon_projet.git'
            }
        }
        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install --upgrade pip
                    venv/bin/pip install -r requirements.txt
                '''
            }
        }
        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/python -m pytest tests/'
            }
        }
        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }
        stage('Secrets Scan - Gitleaks') {
            steps {
                sh 'docker run --rm -v "$PWD:/path" zricethezav/gitleaks:latest detect --source=/path -v'
            }
        }
        stage('Docker Build + Scan') {
            steps {
                sh '''
                    docker build -t mon_app:latest .
                    docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image mon_app:latest
                '''
            }
        }
        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    JENKINS_NODE_COOKIE=dontKillMe nohup venv/bin/python src/app.py > app.log 2>&1 &
                    echo $! > app.pid
                    sleep 5
                    docker run --rm --network host ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5000 || true
                    kill $(cat app.pid) || true
                '''
            }
        }
        stage('Clean') {
            steps {
                sh 'rm -rf venv app.pid app.log'
            }
        }
    }
    post {
        success {
            echo "Pipeline DevSecOps réussi"
        }
        failure {
            echo "Pipeline échoué - faille détectée"
        }
    }
}
