pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'mkdir -p build'
                sh 'cp README.md build/'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'test -s build/README.md'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Archiving build artifact...'
                archiveArtifacts artifacts: 'build/*'
            }
        }
    }
}
