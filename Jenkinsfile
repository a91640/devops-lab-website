pipeline {
    agent { label 'servera' }

    options {
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Validate') {
            steps {
                sh 'test -s index.html'
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['ec2-ubuntu-key']) {
                    sh '''
                        ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes ubuntu@13.62.103.131 'cat > /var/www/html/index.html' < index.html
                    '''
                }
            }
        }

        stage('Verify') {
            steps {
                sshagent(credentials: ['ec2-ubuntu-key']) {
                    sh '''
                        ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes ubuntu@13.62.103.131 'curl -fsS http://localhost/' > deployed.html
                        cmp index.html deployed.html
                    '''
                }
            }
        }
    }
}
