// Multibranch pipeline: runs Ansible. Branch decides what is allowed:
//   feature/*, bugfix/*, hotfix/*  -> lint + syntax + dry run (dev inventory), no deploy
//   develop                        -> deploy to dev
//   main                           -> deploy to prod (manual approval)
pipeline {
  agent any
  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }
  parameters {
    choice(name: 'ENVIRONMENT', choices: ['auto', 'dev', 'prod'], description: 'auto = dev, or prod on main')
    choice(name: 'FUNCTION', choices: ['all', 'apache', 'users', 'files'], description: 'Which function (Ansible tag) to run')
    booleanParam(name: 'DRY_RUN', defaultValue: false, description: 'Only run --check --diff, never deploy')
  }
  environment {
    ANSIBLE_FORCE_COLOR = 'true'
    ANSIBLE_HOST_KEY_CHECKING = 'False'
  }
  stages {
    stage('Resolve target') {
      steps {
        script {
          def branch = env.BRANCH_NAME ?: 'main'
          def envParam = params.ENVIRONMENT ?: 'auto'
          def fn = params.FUNCTION ?: 'all'
          env.TARGET_ENV = (envParam != 'auto') ? envParam : (branch == 'main' ? 'prod' : 'dev')
          env.TAG_ARG = (fn == 'all') ? '' : "--tags ${fn}"
          env.CAN_DEPLOY = (branch in ['develop', 'main'] && !params.DRY_RUN) ? 'true' : 'false'
          if (env.TARGET_ENV == 'prod' && branch != 'main') {
            error("Prod deployments are only allowed from main (branch: ${branch})")
          }
          echo "branch=${branch} env=${env.TARGET_ENV} function=${fn} deploy=${env.CAN_DEPLOY}"
        }
      }
    }
    stage('Install dependencies') {
      steps { sh 'ansible-galaxy collection install -r requirements.yml' }
    }
    stage('Lint') {
      steps {
        sh 'yamllint .'
        sh 'ansible-lint'
      }
    }
    stage('Syntax check') {
      steps { sh 'ansible-playbook -i inventories/${TARGET_ENV}/hosts.ini playbooks/site.yml --syntax-check' }
    }
    stage('Dry run') {
      steps {
        sshagent(credentials: ['ansible-ssh-key']) {
          sh 'ansible-playbook -i inventories/${TARGET_ENV}/hosts.ini playbooks/site.yml ${TAG_ARG} --check --diff'
        }
      }
    }
    stage('Approval') {
      when { allOf { environment name: 'CAN_DEPLOY', value: 'true'; environment name: 'TARGET_ENV', value: 'prod' } }
      steps { input message: 'Deploy to PROD?', ok: 'Deploy' }
    }
    stage('Deploy') {
      when { environment name: 'CAN_DEPLOY', value: 'true' }
      steps {
        sshagent(credentials: ['ansible-ssh-key']) {
          sh 'ansible-playbook -i inventories/${TARGET_ENV}/hosts.ini playbooks/site.yml ${TAG_ARG}'
        }
      }
    }
  }
}
