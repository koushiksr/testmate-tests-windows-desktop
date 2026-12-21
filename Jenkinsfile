pipeline {
  agent { label 'windows-clean' }
  parameters {
    string(name: 'TEST_BRANCH', defaultValue: 'main', description: 'Branch with approved Testmate tests')
    string(name: 'ONLY_TESTS', defaultValue: '', description: 'Optional space-separated node IDs for flaky rerun')
  }
  stages {
    stage('Checkout') {
      steps {
        git branch: params.TEST_BRANCH, url: 'https://github.com/koushiksr/testmate-tests-windows-desktop.git'
      }
    }
    stage('Install Dependencies') {
      steps {
        sh 'python -m pip install -r requirements.txt'
      }
    }
    stage('Run Tests') {
      steps {
        sh 'pytest ${ONLY_TESTS}'
      }
    }
  }
  post {
    always {
      junit allowEmptyResults: true, testResults: 'reports/junit.xml'
    }
  }
}
