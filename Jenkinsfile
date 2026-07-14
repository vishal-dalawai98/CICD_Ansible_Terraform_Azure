pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK21'
    }

    environment {
        TF_IN_AUTOMATION = "true"
        ANSIBLE_HOST_KEY_CHECKING = "False"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "========== BUILD =========="
                    java -version
                    mvn -version
                    mvn clean compile
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    echo "========== UNIT TEST =========="
                    mvn test
                '''
            }

            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh '''
                    echo "========== PACKAGE =========="
                    mvn clean package -DskipTests
                '''
            }
        }

        stage('Terraform Init') {
            steps {
                dir('terraform') {
                    sh '''
                        echo "========== TERRAFORM INIT =========="
                        terraform init
                    '''
                }
            }
        }

        stage('Terraform Validate') {
            steps {
                dir('terraform') {
                    sh '''
                        terraform validate
                    '''
                }
            }
        }

        stage('Terraform Plan') {
            steps {
                dir('terraform') {
                    sh '''
                        terraform plan -out=tfplan
                    '''
                }
            }
        }

        stage('Terraform Apply') {
            steps {
                dir('terraform') {
                    sh '''
                        terraform apply -auto-approve tfplan
                    '''
                }
            }
        }

        stage('Ansible Ping') {
            steps {
                dir('ansible') {
                    sh '''
                        echo "========== ANSIBLE PING =========="

                        ansible all \
                        -i environments/test/hosts \
                        -m ping
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                dir('ansible') {
                    sh '''
                        echo "========== DEPLOY APPLICATION =========="

                        ansible-playbook \
                        -i environments/test/hosts \
                        playbooks/deploy.yml
                    '''
                }
            }
        }

        stage('Application Health Check') {
            steps {
                sh '''
                    echo "========== VERIFY APPLICATION =========="

                    sleep 20

                    curl http://172.196.40.187:8080 || true
                '''
            }
        }

        stage('Approval') {
            steps {
                input message: 'Destroy Azure Infrastructure?', ok: 'Destroy'
            }
        }

        stage('Terraform Destroy') {
            steps {
                dir('terraform') {
                    sh '''
                        terraform destroy -auto-approve
                    '''
                }
            }
        }
    }

    post {

        success {
            echo "======================================"
            echo "Pipeline executed successfully."
            echo "======================================"
        }

        failure {
            echo "======================================"
            echo "Pipeline failed."
            echo "======================================"
        }

        always {
            cleanWs()
        }
    }
}
