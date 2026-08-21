pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        DEPLOY_DIR = '/opt/jenkins-python-demo'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading the latest Python source from GitHub...'
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    python3 --version
                    python3 -m venv .venv
                    .venv/bin/python --version
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    rm -rf dist
                    mkdir -p dist
                    cp app.py calculator.py README.md dist/
                    .venv/bin/python -m compileall -q dist
                    echo "Python source compiled successfully."
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    PYTHONPATH=. .venv/bin/python -m unittest discover \
                    -s tests -p 'test_*.py' -v
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    rsync -av --delete --exclude '__pycache__' \
                    dist/ "${DEPLOY_DIR}/"
                    chmod -R 755 "${DEPLOY_DIR}"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    python3 "${DEPLOY_DIR}/app.py" add 12 8 \
                    | grep -Fx 'Result: 20'
                    echo "Deployment smoke test passed."
                '''
            }
        }
    }

    post {
        success {
            echo 'Python CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. The tested version was not deployed.'
        }

        always {
            cleanWs()
        }
    }
}
