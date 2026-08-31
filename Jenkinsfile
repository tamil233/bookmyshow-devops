pipeline {
    agent any

    tools {
        nodejs 'node23'
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '404420994213'
        ECR_REPOSITORY = 'bookmyshow'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        ECR_IMAGE = "${ECR_REGISTRY}/${ECR_REPOSITORY}:latest"
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                cleanWs()
                git branch: 'main',
                    url: 'https://github.com/KastroVKiran/Book-My-Show.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('bookmyshow-app') {
                    sh '''
                        rm -rf node_modules
                        npm install --legacy-peer-deps
                    '''
                }
            }
        }

        stage('Build React Application') {
            steps {
                dir('bookmyshow-app') {
                    sh '''
                        export NODE_OPTIONS=--openssl-legacy-provider
                        npm run build
                    '''
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs . \
                      --exit-code 0 \
                      --format table \
                      -o trivyfs.txt
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${ECR_IMAGE} \
                      -f bookmyshow-app/Dockerfile \
                      bookmyshow-app
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --exit-code 0 \
                      --format table \
                      -o trivyimage.txt \
                      ${ECR_IMAGE}
                '''
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                      --region ${AWS_REGION} | \
                    docker login \
                      --username AWS \
                      --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push ${ECR_IMAGE}
                '''
            }
        }

        stage('Deploy using Ansible') {
            steps {
                sh '''
                    cd ansible

                    ansible-playbook \
                      -i inventory.ini \
                      deploy-bms.yml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get nodes
                    kubectl get pods -l app=bms
                    kubectl get svc bms-service
                    kubectl get ingress bms-ingress
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'trivyfs.txt,trivyimage.txt',
                allowEmptyArchive: true
            )
        }

        success {
            echo 'BookMyShow CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'BookMyShow CI/CD pipeline failed.'
        }
    }
}
