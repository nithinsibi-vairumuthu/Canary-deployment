pipeline {
    agent any

    environment {
        AWS_REGION = "ap-south-1"
        CLUSTER_NAME = "devops-eks-cluster"

        ECR_REPO = "730335674713.dkr.ecr.ap-south-1.amazonaws.com/prod-app"
        IMAGE_TAG = "${env.GIT_COMMIT[0..6]}-${BUILD_NUMBER}"
        IMAGE = "${ECR_REPO}:${IMAGE_TAG}"
    }

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${IMAGE} .
                """
            }
        }

        stage('Login to AWS ECR') {
            steps {
                withCredentials([
                    string(credentialsId: 'AWS_ACCESS_KEY_ID', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'AWS_SECRET_ACCESS_KEY', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                    sh """
                    aws ecr get-login-password --region ${AWS_REGION} \
                    | docker login --username AWS --password-stdin ${ECR_REPO}
                    """
                }
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh """
                docker push ${IMAGE}
                echo "Image pushed: ${IMAGE}"
                """
            }
        }

        stage('Configure Kubeconfig') {
            steps {
                sh """
                aws eks update-kubeconfig \
                --region ${AWS_REGION} \
                --name ${CLUSTER_NAME}
                """
            }
        }

        stage('Deploy to Dev') {
            when {
                branch 'dev'
            }

            steps {
                sh """
                kubectl create namespace dev --dry-run=client -o yaml | kubectl apply -f -

                sed -i 's|IMAGE_PLACEHOLDER|${IMAGE}|g' k8s/deployment.yaml

                kubectl apply -n dev -f k8s/deployment.yaml
                kubectl apply -n dev -f k8s/service.yaml

                kubectl rollout status deployment/eks-demo -n dev --timeout=120s
                """
            }
        }

        stage('Approve Production Deployment') {
            when {
                branch 'main'
            }

            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy ${IMAGE_TAG} to Production?"
                }
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }

            steps {
                sh """
                kubectl create namespace prod --dry-run=client -o yaml | kubectl apply -f -

                sed -i 's|IMAGE_PLACEHOLDER|${IMAGE}|g' k8s/deployment.yaml

                kubectl apply -n prod -f k8s/deployment.yaml
                kubectl apply -n prod -f k8s/service.yaml

                kubectl rollout status deployment/eks-demo -n prod --timeout=180s
                """
            }
        }

    }

    post {

        success {
            echo "Deployment successful - ${IMAGE_TAG}"
        }

        failure {
            echo "Pipeline failed"
        }

        always {
            sh """
            docker rmi ${IMAGE} || true
            docker image prune -f
            """
        }
    }
}
