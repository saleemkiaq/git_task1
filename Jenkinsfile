pipeline {
    agent {
       label 'my-agent'
     }

    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Jenkins Project'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Jenkins Project'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Jenkins Project'
            }
        }
       stage('Archive') {
            steps {
               sh 'echo "Jenkins Build Artifact" > build-output.txt'
               archiveArtifacts artifacts: 'build-output.txt', fingerprint: true
            }
        }
    }
}
