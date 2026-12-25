// pre build section
pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        COURSE = "Jenkins"
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')

        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')

        booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')

        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')

        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    }

    //  build section
    stages {
        stage('Build') {
            steps {
                script{
                    sh """
                      echo "building"
                      echo "course is : ${COURSE}"
                      echo "name of the person is : {params.PERSON}"
                      echo "biography : {params.BIOGRAPHY}"

                      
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
             when {
                // Evaluates the boolean parameter directly
                expression { "${params.DEPLOY}" == "true" }
            }
            /* input {
                message "Should we continue?"
                ok "Yes, we should."
                submitter "alice,bob"
                parameters {
                    string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
                } */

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
   
