
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }

    environment {
        AWS_REGION = 'ap-southeast-2'
        ECR_REPO   = 'aws-devops-app'
        EKS_CLUSTER = 'prod-eks'
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    parameters {
        booleanParam(
            name: 'DEPLOY_ONLY',
            defaultValue: false,
            description: 'Skip build, test, image build and push. Only run the Helm deploy with an image already in ECR.'
        )
        string(
            name: 'DEPLOY_TAG',
            defaultValue: '',
            description: 'Image tag to deploy when DEPLOY_ONLY is checked. Leave empty to redeploy the tag currently running in the cluster.'
        )
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Initialize AWS') {
            steps {
                script {
                    env.AWS_ACCOUNT_ID = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    env.REGISTRY = "${env.AWS_ACCOUNT_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
                    env.IMAGE = "${env.REGISTRY}/${env.ECR_REPO}:${env.IMAGE_TAG}"

                    // Tag the deploy stage will use: the new build, or an existing image for deploy-only runs.
                    env.DEPLOY_IMAGE_TAG = env.IMAGE_TAG

                    if (params.DEPLOY_ONLY) {
                        def tag = params.DEPLOY_TAG?.trim()

                        if (!tag) {
                            // Reuse the tag currently running in the cluster
                            tag = sh(
                                script: '''
                                    aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER" >/dev/null
                                    kubectl get deployment aws-devops-app -n default \
                                      -o jsonpath='{.spec.template.spec.containers[0].image}' | awk -F: '{print $NF}'
                                ''',
                                returnStdout: true
                            ).trim()
                        }

                        if (!tag) {
                            error('DEPLOY_ONLY: no DEPLOY_TAG given and no running deployment found to take a tag from.')
                        }

                        if (!(tag ==~ /^[A-Za-z0-9_.-]{1,128}$/)) {
                            error("DEPLOY_ONLY: '${tag}' is not a valid image tag.")
                        }

                        // Fail early if the image is not in ECR
                        sh """
                            aws ecr describe-images --region "\$AWS_REGION" \
                              --repository-name "\$ECR_REPO" --image-ids imageTag=${tag} >/dev/null
                        """

                        env.DEPLOY_IMAGE_TAG = tag
                    }
                }

                sh '''
                    echo "AWS Account: $AWS_ACCOUNT_ID"
                    echo "Region: $AWS_REGION"
                    echo "Deploy only: $DEPLOY_ONLY"
                    echo "Image tag to deploy: $DEPLOY_IMAGE_TAG"
                '''
            }
        }

        stage('Build and Test') {
            when { expression { !params.DEPLOY_ONLY } }
            steps {
                sh 'mvn -B clean verify'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            when { expression { !params.DEPLOY_ONLY } }
            steps {
                sh 'docker build -t "$IMAGE" .'
            }
        }

        stage('Push to ECR') {
            when { expression { !params.DEPLOY_ONLY } }
            steps {
                sh '''
                    aws ecr get-login-password --region "$AWS_REGION" |
                    docker login --username AWS --password-stdin "$REGISTRY"

                    docker push "$IMAGE"

                    docker logout "$REGISTRY"
                '''
            }
        }

        
stage('Deploy to EKS (Helm)') {
    steps {
        sh '''
            set -e

            aws eks update-kubeconfig \
              --region "$AWS_REGION" \
              --name "$EKS_CLUSTER"

            helm upgrade --install aws-devops-app helm/aws-devops-app \
              --namespace default \
              --set-string image.repository="$REGISTRY/$ECR_REPO" \
              --set-string image.tag="$DEPLOY_IMAGE_TAG" \
              --wait \
              --atomic \
              --timeout 5m

            kubectl rollout status deployment/aws-devops-app \
              -n default \
              --timeout=300s

            kubectl get pods \
              -n default \
              -l app=aws-devops-app
        '''
    }
}

    }

    post {
        success {
            echo "Successfully deployed ${env.DEPLOY_IMAGE_TAG}"
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }

        always {
            sh 'if [ "$DEPLOY_ONLY" != "true" ]; then docker image rm "$IMAGE" || true; fi'
            cleanWs()
        }
    }
}
