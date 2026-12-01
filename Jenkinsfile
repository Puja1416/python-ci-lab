pipeline {
    agent any

    parameters {
        string(name: 'APP_VERSION', defaultValue: '1.0', description: 'Application version')

        choice(
            name: 'ENV',
            choices: ['dev', 'test', 'prod'],
            description: 'Target environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run tests?'
        )
    }

    stages {
        stage('Info') {
            steps {
                echo "Environment: ${params.ENV}"
                echo "Application Version: ${params.APP_VERSION}"
            }
        }

        stage('Test') {
            when {
                expression {
                    params.RUN_TESTS == true
                }
            }
            steps {
                echo 'Running tests...'
            }
        }

        stage('Approval for prod') {
            when {
                expression {
                    params.ENV == 'prod'
                }
            }
            steps {
                input message: 'Deploy to PROD?', ok: 'Yes, deploy'
            }
        }

        stage('Deployment') {
            steps {
                echo "Deploying version ${params.APP_VERSION} to ${params.ENV}"
                echo 'Deployment simulation completed!'
            }
        }
    }
}
