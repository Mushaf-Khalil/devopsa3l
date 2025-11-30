pipeline {
  agent any
  tools {
    jdk 'JDK17'
    maven 'Maven3'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps { bat 'mvn -B clean package' }
    }
    stage('Run') {
      steps { bat 'java -cp target\\classes com.comsats.lab3.App' }
    }
  }
  post {
    success { echo 'Build succeeded' }
    failure { echo 'Build failed' }
  }
}
