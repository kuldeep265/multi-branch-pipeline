pipeline {

    agent any

    stages {

        stage('Print Branch') {

            steps {

                bat 'echo Building Branch'

                echo env.BRANCH_NAME

            }

        }

        stage('Build') {

            steps {

               echo 'Building the project...'

            }

        }

    }

    post {

        success {

            echo 'Branch Build Success'

        }

    }

}