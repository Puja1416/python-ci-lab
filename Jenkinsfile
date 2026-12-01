pipeline {

    agent any

    parameters {
        booleanParam(
            name: 'RUN_LINT',
            defaultValue: true,
            description: 'Run Python linting'
        )
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Lint') {
            when {
                expression {
                    return params.RUN_LINT
                }
            }

            steps {
                sh '''
                    .venv/bin/flake8
 check app.py test_app.py
                '''
            }
        }

        stage('Unit Testing') {
            steps {
                sh '''
                    mkdir -p reports
                    .venv/bin/pytest -v \
                    --junitxml=reports/junit.xml
                '''
            }
        }

        stage('Build Artifact') {
            steps {
                sh '''
                    mkdir -p dist
                    echo "Python CI Build Successful" > dist/build-info.txt
                '''
            }
        }

    }

    post {
    always {
        script {
            if (fileExists('reports/junit.xml')) {
                junit 'reports/junit.xml'
            } else {
                echo 'JUnit report not generated'
            }
        }

        archiveArtifacts artifacts: 'dist/*',
                         fingerprint: true,
                         allowEmptyArchive: true
    }
}
}
