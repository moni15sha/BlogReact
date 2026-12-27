pipeline {
  agent any

  environment {
    AWS_REGION = 'ap-south-1'
    ECR        = '219818469873.dkr.ecr.ap-south-1.amazonaws.com'
    NEXUS      = 'localhost:8082'
    NAMESPACE  = 'blog'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
        script {
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
          echo "Image version for this build: ${env.IMAGE_TAG}"
        }
      }
    }

    stage('Build & Test') {
      parallel {
        stage('Backend') {
          steps {
            dir('backend') {
              sh 'npm ci'
              sh 'npm test'
            }
          }
        }
        stage('Frontend') {
          steps {
            dir('frontend') {
              sh 'npm ci'
              sh 'npm run build'
            }
          }
        }
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonar') {
          sh """
            ${tool 'sonar-scanner'}/bin/sonar-scanner \
              -Dsonar.projectKey=blogapp \
              -Dsonar.projectName=BlogApp \
              -Dsonar.sources=backend/src,frontend/src \
              -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/coverage/** \
              -Dsonar.javascript.lcov.reportPaths=backend/coverage/lcov.info
          """
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }

    stage('Docker Build') {
      steps {
        sh "docker build -t blog-backend:${IMAGE_TAG} backend"
        sh "docker build -t blog-frontend:${IMAGE_TAG} frontend"
      }
    }

    stage('Trivy Scan') {
      steps {
        sh '''
          for img in blog-backend blog-frontend; do
            # Full HIGH/CRITICAL report (kept as build artifact)
            trivy image --no-progress --severity HIGH,CRITICAL --format table \
              -o trivy-$img.txt $img:$IMAGE_TAG
            # Security gate: fail the build on fixable CRITICAL vulnerabilities
            trivy image --no-progress --severity CRITICAL --ignore-unfixed \
              --exit-code 1 $img:$IMAGE_TAG
          done
        '''
      }
      post {
        always { archiveArtifacts artifacts: 'trivy-*.txt', allowEmptyArchive: true }
      }
    }

    stage('Push to ECR & Nexus') {
      steps {
        sh 'aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR'
        withCredentials([usernamePassword(credentialsId: 'nexus-creds', usernameVariable: 'NX_USER', passwordVariable: 'NX_PASS')]) {
          sh 'echo "$NX_PASS" | docker login $NEXUS -u "$NX_USER" --password-stdin'
        }
        sh '''
          for img in blog-backend blog-frontend; do
            for reg in $ECR $NEXUS; do
              docker tag $img:$IMAGE_TAG $reg/$img:$IMAGE_TAG
              docker push $reg/$img:$IMAGE_TAG
            done
          done
        '''
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh '''
          kubectl apply -f k8s/configmap.yaml -f k8s/networkpolicy.yaml -f k8s/ingress.yaml
          kubectl -n $NAMESPACE set image deployment/backend  backend=$ECR/blog-backend:$IMAGE_TAG
          kubectl -n $NAMESPACE set image deployment/frontend frontend=$ECR/blog-frontend:$IMAGE_TAG
          kubectl -n $NAMESPACE annotate deployment/backend  kubernetes.io/change-cause="Jenkins build $IMAGE_TAG" --overwrite
          kubectl -n $NAMESPACE annotate deployment/frontend kubernetes.io/change-cause="Jenkins build $IMAGE_TAG" --overwrite
        '''
      }
    }

    stage('Deployment Validation') {
      steps {
        sh '''
          kubectl -n $NAMESPACE rollout status deployment/backend  --timeout=300s
          kubectl -n $NAMESPACE rollout status deployment/frontend --timeout=300s
          kubectl -n $NAMESPACE get pods -o wide
          ALB=$(kubectl -n $NAMESPACE get ingress blog-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
          echo "Application URL: http://$ALB"
          curl -sf -o /dev/null -w "Frontend HTTP %{http_code}\\n" http://$ALB/
          curl -sf -o /dev/null -w "Backend API HTTP %{http_code}\\n" http://$ALB/api/posts
        '''
      }
    }
  }

  post {
    success {
      echo "Deployed version ${env.IMAGE_TAG} successfully"
    }
    failure {
      echo 'Pipeline failed - rolling back if deployment had started'
      sh 'kubectl -n $NAMESPACE rollout undo deployment/backend  || true'
      sh 'kubectl -n $NAMESPACE rollout undo deployment/frontend || true'
    }
    always {
      sh 'docker image prune -f || true'
    }
  }
}
