pipeline {
    agent {
    label 'rootless-user-agent'
	}

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        FRONTEND_IMAGE = 'gayan2223/smart-parking-frontend'
        BACKEND_IMAGE  = 'gayan2223/smart-parking-backend'
        ANSIBLE_DIR    = '/home/user/smart-parking-ansible'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Smart Parking System...'
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    docker --version
                    docker compose version
                    ansible-playbook --version
                    test -f "$ANSIBLE_DIR/deploy.yml"
                    test -f "$ANSIBLE_DIR/inventory.ini"
                    test -r /home/user/.ssh/smart-parking-azure
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building frontend and backend images...'
                sh 'docker compose build'
            }
        }

        stage('Tag Docker Images') {
            steps {
                sh '''
                    docker tag ${FRONTEND_IMAGE}:latest ${FRONTEND_IMAGE}:${BUILD_NUMBER}
                    docker tag ${BACKEND_IMAGE}:latest ${BACKEND_IMAGE}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'DOCKER_HUB',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKER_PASSWORD" |
                            docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${FRONTEND_IMAGE}:latest
                        docker push ${FRONTEND_IMAGE}:${BUILD_NUMBER}

                        docker push ${BACKEND_IMAGE}:latest
                        docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Deploy to Azure using Ansible') {
            steps {
                dir('/home/user/smart-parking-ansible') {
                    sh '''
                        ansible-playbook \
                            -i inventory.ini \
                            deploy.yml
                    '''
                }
            }
        }

        stage('Verify Azure Deployment') {
            steps {
                sh '''
                    curl -fsS --max-time 20 http://104.208.100.173/ \
                        -o /dev/null
                '''

                echo 'Azure deployment verification completed.'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }

        success {
            echo 'SUCCESS: Smart Parking deployed to Azure!'
        }

        failure {
            echo 'ERROR: Smart Parking CI/CD pipeline failed!'
        }
    }
}
