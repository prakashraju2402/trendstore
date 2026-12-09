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

    stage('Push to DockerHub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                         usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker push $IMAGE:$TAG
            docker push $IMAGE:latest
          '''
        }
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh '''
          aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION
          kubectl apply -f k8s/
          kubectl set image deployment/trendstore trendstore=$IMAGE:$TAG
          kubectl rollout status deployment/trendstore --timeout=180s
          kubectl get pods,svc
        '''
      }
    }
  }
}
