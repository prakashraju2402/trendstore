// Declarative CI/CD pipeline: build image -> push to DockerHub -> deploy to EKS
pipeline {
  agent any

  environment {
    IMAGE      = "prakashraju2402/trendstore"
    TAG        = "${BUILD_NUMBER}"
    AWS_REGION = "us-east-1"
    CLUSTER    = "trendstore-cluster"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .'
      }
    }
