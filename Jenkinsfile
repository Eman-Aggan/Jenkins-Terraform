pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'eu-north-1'   
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh 'terraform init -input=false'
                }
            }
        }

        stage('Terraform Plan') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh 'terraform plan -input=false'
                }
            }
        }

        stage('Review / Manual Approval') {
            steps {
                input message: 'Did you review the Plan Apply؟', ok: 'Approve'
            }
        }

        stage('Terraform Apply') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh 'terraform apply -auto-approve -input=false'
                }
            }
        }
    }

    post {
        failure { echo 'Pipeline failed -  Git ' }
        success { echo 'Infrastructure applied successfully' }
    }
}
