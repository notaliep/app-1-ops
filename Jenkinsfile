pipeline {
    agent any

    parameters {
        string(name: 'GREETING', defaultValue: 'Hello', description: 'Greeting message')
        choice(name: 'BRANCH', choices: ['main', 'develop', 'feature'], description: 'Branch to build')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Run the Deploy stage?')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/PeterPorzuczek/TimeRiddle.git'
            }
        }
        stage('Example') {
            steps {
                echo "Greeting: ${params.GREETING}"
                echo "Branch: ${params.BRANCH}"
                echo "Deploy: ${params.DEPLOY}"
            }
        }
        stage('Build') {
            steps {
                echo 'Building..'
                // Tutaj mogą znaleźć się komendy budujące twoją aplikację, np. mvn clean install
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
                // Komendy uruchamiające testy, np. mvn test
            }
        }
        stage('Deploy') {
            when {
                expression { params.DEPLOY }
            }
            steps {
                echo 'Deploying..'
                // Skrypty do deploymentu aplikacji
            }
        }
    }
}
