- Git code clone
2. Sonarqube analyis
3. Qulity Gate
4. Docker build Image   -- > Npm install (node)
5. Docker push image
6. Docker image deploy ec2  - Code deploy ( npm start)


pipeline {
    agent any

    environment {
        GIT_REPO = "https://github.com/username/sample-app.git"
        GIT_BRANCH = "main"

        IMAGE_NAME = "dockerhubusername/sample-app"
        IMAGE_TAG = "${BUILD_NUMBER}"

        SONARQUBE_ENV = "SonarQube"

        EC2_HOST = "13.123.21.87"
        EC2_USER = "deploy_user"

        DOCKER_CREDENTIALS = "dockerhub-creds"
    }

    tools {
        nodejs 'NodeJS'
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: "${GIT_BRANCH}",
                    url: "${GIT_REPO}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_ENV}") {
                    sh '''
                    sonar-scanner \
                        -Dproject.settings=sonar-project.properties
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS}",
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {

                    sh '''
                    echo $PASSWORD | docker login -u $USERNAME --password-stdin
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                sh """
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Deploy to EC2') {
            steps {

                sshagent(['ec2-ssh-key']) {

                    sh """
                    ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} '

                    docker pull ${IMAGE_NAME}:latest

                    docker stop sample-app || true

                    docker rm sample-app || true

                    docker run -d \
                        --name sample-app \
                        -p 80:2001 \
                        --restart always \
                        ${IMAGE_NAME}:latest

                    '
                    """
                }

            }
        }

    }

    post {

        success {
            echo "Deployment Successful"
        }

        failure {
            echo "Pipeline Failed"
        }

    }
}
