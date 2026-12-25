// pre build section
pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    //  build section
    stages {
        stage('Build') {
            steps {
                script{
                    sh """
                      echo "Building the application"
                      
                    """
                }
            }
        }
        stage('Test') {
            steps {
                script{
                    sh """
                      echo "Running tests"
                      
                    """
                }
            }
        }
        stage('Deploy') {
            steps {
                script{
                    sh """
                      echo "Deploying application"
                      
                    """
                }
            }
        }

    }
    // post build section, here configuration of slack or email takes place
    post {
        always {
            echo "Pipeline execution completed"
        }
        success {
            echo "Pipeline execution success"
        }
        failure {
            echo "Pipeline execution  failed"
        }
    }
}
   
