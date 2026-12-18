pipeline {
  agent any
  options {
    skipDefaultCheckout(true)
  }
  parameters {
    booleanParam(name: 'RUN_AWS_DEMO', defaultValue: false,
                 description: 'Request an AWS sandbox apply and destroy after validation')
  }
  stages {
    stage('Checkout') {
      steps {
        cleanWs()
        checkout scm
      }
    }
    stage('Validate Terraform') {
      steps {
        sh 'terraform init -backend=false -input=false'
        sh 'terraform validate'
      }
    }
    stage('TFLint') {
      agent {
        docker {
          image 'ghcr.io/terraform-linters/tflint'
          args '-i --entrypoint='
          reuseNode true
        }
      }
      steps {
        sh 'tflint --no-color'
      }
    }
    stage('tfsec') {
      agent {
        docker {
          image 'tfsec/tfsec-ci'
          reuseNode true
        }
      }
      steps {
        sh 'tfsec . --no-color'
      }
    }
    stage('AWS sandbox demo') {
      when {
        expression { params.RUN_AWS_DEMO == true && !env.CHANGE_ID }
      }
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          input message: 'Apply and then destroy this Terraform configuration in the AWS sandbox in us-east-2?', ok: 'Run sandbox demo'
        }
        withAWS(credentials: 'aadi_aws', region: 'us-east-2') {
          sh 'terraform init -input=false'
          sh 'terraform apply -auto-approve -input=false -no-color'
          sh 'terraform destroy -auto-approve -input=false -no-color'
        }
      }
    }
  }
  post {
    always {
      slackSend channel: 'jenkin_notifi',
                message: "${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open>)"
    }
  }
}
