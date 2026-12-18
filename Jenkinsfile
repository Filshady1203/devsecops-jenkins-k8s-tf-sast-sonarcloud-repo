def app

pipeline {
    agent any
    tools {
        maven 'Maven_3_8_4'
    }
    stages {
        stage('CompileandRunSonarAnalysis') {
            steps {
                sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=terraformproject -Dsonar.organization=awsdevsecopsjavaproject -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=fd187fdb35fb095ca2c52ef8b26f8a972626519a'
            }
        }
        stage('RunSCAAnalysisUsingSnyk') {
            steps {
                withCredentials([string(credentialsId: 'SNYK_TOKEN', variable: 'SNYK_TOKEN')]) {
                    sh 'mvn io.snyk:snyk-maven-plugin:test -DapiToken=${SNYK_TOKEN} -fn'
                }
            }
        }
        stage('Build') {
            steps {
                withDockerRegistry([credentialsId: 'dockerlogin', url: '']) {
                    script {
                        app = docker.build("filshady0016:latest")
                    }
                }
            }
        }
        stage('Push') {
            steps {
                script {
                    docker.withRegistry('https://282031058337.dkr.ecr.us-east-2.amazonaws.com', 'ecr:us-east-2:aws-credentials') {
                        app.push("latest")
                    }
                }
            }
        }
        stage('Kubernetes Deployment of Filshady0016 Bugg Web Application') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh '''
                        export KUBECONFIG=$WORKSPACE/kubeconfig
                        aws eks update-kubeconfig --region us-east-2 --name kubernetes-cluster
                        kubectl create namespace devsecops --dry-run=client -o yaml | kubectl apply -f -
                        kubectl apply -f deployment.yaml --namespace=devsecops
                        kubectl rollout restart deployment -n devsecops
                    '''
                }
            }
        }
    }
    post {
        always {
            sh 'docker image prune -f'
            cleanWs()
        }
    }
}
