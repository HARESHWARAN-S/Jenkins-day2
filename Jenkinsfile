pipeline {
    agent any

    tools {
        terraform 'Terraform'
    }

    stages {
        stage('Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Plan') {
            steps {
                sh 'terraform plan -out=tfplan'
            }
        }

        stage('Approval') {
            when {
                branch 'master'
            }
            steps {
                input message: 'Approve Terraform Apply?',
                      ok: 'Deploy'
            }
        }

        stage('Apply') {
            when {
                branch 'master'
            }
            steps {
                sh 'terraform apply -auto-approve tfplan'
            }
        }
    }
}
