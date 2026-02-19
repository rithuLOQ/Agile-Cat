pipeline {
    agent any

    parameters {
        booleanParam(name: 'RUN_TEST', defaultValue: true, description: 'Check this to run the test stage')
        choice(name: 'BROWSER', choices: ['Chrome', 'Firefox', 'Edge'], description: 'Pick a browser')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code has been pulled from GitHub.'
            }
        }

        stage('Execute Test') {
            steps {
                script {
                    if (params.RUN_TEST == true) {
                        bat 'echo Running Test on ' + params.BROWSER
                    } else {
                        echo 'Skipping tests as per user request.'
                    }
                }
            }
        }
    }
}