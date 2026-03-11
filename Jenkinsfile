pipeline {
  agent any

  stages {

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t my-apache .'
      }
    }

    stage('Run Container') {
      steps {
        sh 'docker run -d -p 8080:80 my-apache'
      }
    }

  }
}