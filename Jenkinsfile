pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling Terraform code from GitHub...'
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Terraform Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Terraform Plan') {
            steps {
                sh 'terraform plan'
            }
        }

        stage('Manual Approval') {
            steps {
                input message: 'Approve Terraform Apply for Production?', ok: 'Apply'
            }
        }

        stage('Terraform Apply') {
            steps {
                sh 'terraform apply -auto-approve'
            }
        }
    }

    post {

        success {
            echo 'Terraform deployment successful!'
        }

        failure {
            echo 'Terraform deployment failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}