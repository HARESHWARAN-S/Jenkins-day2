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
                expression { env.GIT_BRANCH == 'origin/main' }
            }
            steps {
                input message: 'Approve Terraform Apply?',
                      ok: 'Deploy'
            }
        }

        stage('Apply') {
            when {
                expression { env.GIT_BRANCH == 'origin/main' }
            }
            steps {
                sh 'terraform apply -auto-approve tfplan'
            }
        }
    }
}
