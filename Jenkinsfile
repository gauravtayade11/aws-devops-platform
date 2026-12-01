// Build once, promote the same image through dev -> staging -> prod.
// Environments differ ONLY by Kubernetes namespace (same cluster, same chart, same values).

// ---- helpers -------------------------------------------------------------

def selected(String envName) {
    return params.TARGET_ENV == 'all' || params.TARGET_ENV == envName
}

def deployEnv(String ns, String replicas) {
    withEnv(["TARGET_NS=${ns}", "REPLICAS=${replicas}"]) {
        sh '''
            set -e

            aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER" >/dev/null

            helm upgrade --install aws-devops-app helm/aws-devops-app \
              --namespace "$TARGET_NS" --create-namespace \
              --set-string image.repository="$REGISTRY/$ECR_REPO" \
              --set-string image.tag="$DEPLOY_IMAGE_TAG" \
              --set replicaCount="$REPLICAS" \
              --wait \
              --atomic \
              --timeout 5m

            kubectl rollout status deployment/aws-devops-app -n "$TARGET_NS" --timeout=300s
            kubectl get pods -n "$TARGET_NS" -l app=aws-devops-app
        '''
    }
}

def smokeTest(String ns) {
    withEnv(["TARGET_NS=${ns}"]) {
        sh '''
            set -e

            rollback() {
              echo "SMOKE TEST FAILED in namespace $TARGET_NS"
              REVS=$(helm history aws-devops-app -n "$TARGET_NS" | tail -n +2 | wc -l)
              if [ "$REVS" -gt 1 ]; then
                echo "Rolling back to the previous Helm revision"
                helm rollback aws-devops-app -n "$TARGET_NS" --wait --timeout 5m
              else
                echo "No previous revision to roll back to"
              fi
              exit 1
            }

            # retry for ~2 minutes: a new ALB and its targets take time to turn healthy
            check() {
              for i in $(seq 1 12); do
                if curl -fsS --max-time 10 "$1"; then echo; return 0; fi
                sleep 10
              done
              return 1
            }

            # wait up to 5 minutes for the controller to publish the ALB address
            ALB=""
            for i in $(seq 1 30); do
              ALB=$(kubectl get ingress aws-devops-app -n "$TARGET_NS" \
                -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true)
              [ -n "$ALB" ] && break
              sleep 10
            done
            [ -n "$ALB" ] || { echo "Ingress has no ALB address"; rollback; }
            echo "ALB: $ALB"

            check "http://$ALB/actuator/health" || rollback
            check "http://$ALB/db-check"        || rollback

            echo "Smoke test passed in $TARGET_NS"
        '''
    }
}

// ---- pipeline ------------------------------------------------------------

pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }

    environment {
        AWS_REGION  = 'ap-southeast-2'
        ECR_REPO    = 'aws-devops-app'
        EKS_CLUSTER = 'prod-eks'
        IMAGE_TAG   = "${BUILD_NUMBER}"

        // The only thing that differs between environments.
        NS_DEV     = 'dev'
        NS_STAGING = 'staging'
        NS_PROD    = 'prod'

        // Jenkins users/groups allowed to approve a prod deploy (comma separated). Empty = any user who can run the job.
        PROD_APPROVERS = ''
    }

    parameters {
        choice(
            name: 'TARGET_ENV',
            choices: ['all', 'dev', 'staging', 'prod'],
            description: 'all = dev -> staging -> prod (prod needs approval). Or deploy to a single environment.'
        )
        booleanParam(
            name: 'DEPLOY_ONLY',
            defaultValue: false,
            description: 'Skip build, test, image build and push. Only deploy an image already in ECR.'
        )
        string(
            name: 'DEPLOY_TAG',
            defaultValue: '',
            description: 'Image tag to deploy when DEPLOY_ONLY is checked. Leave empty to reuse the tag running in the first selected environment.'
        )
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 90, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '5'))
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

                    // Tag every environment will receive: the new build, or an existing image for deploy-only runs.
                    env.DEPLOY_IMAGE_TAG = env.IMAGE_TAG

                    if (params.DEPLOY_ONLY) {
                        def tag = params.DEPLOY_TAG?.trim()

                        if (!tag) {
                            // Reuse the tag currently running in the first selected environment
                            def lookupNs = selected('dev') ? env.NS_DEV : (selected('staging') ? env.NS_STAGING : env.NS_PROD)
                            tag = sh(
                                script: """
                                    aws eks update-kubeconfig --region "\$AWS_REGION" --name "\$EKS_CLUSTER" >/dev/null
                                    kubectl get deployment aws-devops-app -n ${lookupNs} \
                                      -o jsonpath='{.spec.template.spec.containers[0].image}' | awk -F: '{print \$NF}'
                                """,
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
                    echo "AWS Account : $AWS_ACCOUNT_ID"
                    echo "Region      : $AWS_REGION"
                    echo "Target env  : $TARGET_ENV"
                    echo "Deploy only : $DEPLOY_ONLY"
                    echo "Image tag   : $DEPLOY_IMAGE_TAG"
                    echo "Namespaces  : dev=$NS_DEV staging=$NS_STAGING prod=$NS_PROD"
                '''
            }
        }

        stage('Validate Helm Chart') {
            steps {
                sh '''
                    set -e
                    helm lint helm/aws-devops-app \
                      --set-string image.repository="$REGISTRY/$ECR_REPO" \
                      --set-string image.tag="$DEPLOY_IMAGE_TAG"
                    helm template aws-devops-app helm/aws-devops-app \
                      --set-string image.repository="$REGISTRY/$ECR_REPO" \
                      --set-string image.tag="$DEPLOY_IMAGE_TAG" >/dev/null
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

        // ---------------- dev ----------------
        stage('Deploy: dev') {
            when { expression { selected('dev') } }
            steps {
                deployEnv(env.NS_DEV, '1')
            }
        }
        stage('Smoke Test: dev') {
            when { expression { selected('dev') } }
            steps {
                smokeTest(env.NS_DEV)
            }
        }

        // ---------------- staging ----------------
        stage('Deploy: staging') {
            when { expression { selected('staging') } }
            steps {
                deployEnv(env.NS_STAGING, '1')
            }
        }
        stage('Smoke Test: staging') {
            when { expression { selected('staging') } }
            steps {
                smokeTest(env.NS_STAGING)
            }
        }

        // ---------------- prod (manual gate) ----------------
        stage('Approve: prod') {
            when { expression { selected('prod') } }
            steps {
                script {
                    timeout(time: 30, unit: 'MINUTES') {
                        def args = [
                            message: "Deploy image ${env.DEPLOY_IMAGE_TAG} to PROD (namespace ${env.NS_PROD})?",
                            ok: 'Deploy to prod'
                        ]
                        if (env.PROD_APPROVERS?.trim()) {
                            args.submitter = env.PROD_APPROVERS.trim()
                        }
                        input(args)
                    }
                }
            }
        }
        stage('Deploy: prod') {
            when { expression { selected('prod') } }
            steps {
                deployEnv(env.NS_PROD, '2')
            }
        }
        stage('Smoke Test: prod') {
            when { expression { selected('prod') } }
            steps {
                smokeTest(env.NS_PROD)
            }
        }
    }

    post {
        success {
            echo "Successfully deployed ${env.DEPLOY_IMAGE_TAG} to: ${params.TARGET_ENV}"
        }

        failure {
            echo 'Pipeline failed. Check the stage logs. Diagnostics follow.'
            sh '''
                for ns in "$NS_DEV" "$NS_STAGING" "$NS_PROD"; do
                  echo "--- $ns ---"
                  kubectl get pods -n "$ns" -l app=aws-devops-app 2>/dev/null || true
                  kubectl get events -n "$ns" --sort-by=.lastTimestamp 2>/dev/null | tail -n 10 || true
                done
            '''
        }

        always {
            sh 'if [ "$DEPLOY_ONLY" != "true" ]; then docker image rm "$IMAGE" || true; fi'
            cleanWs()
        }
    }
}
