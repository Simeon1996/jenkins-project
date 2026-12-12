pipeline {
    agent any

    environment {
        APP_NAME = 'my-application'
    }

    parameters {
        choice(
            name: 'ENV',
            choices: ['dev', 'staging', 'production'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Deploy') {
            steps {
                echo "Deploying ${APP_NAME} to ${params.ENV}"
            }
        }
    }
}