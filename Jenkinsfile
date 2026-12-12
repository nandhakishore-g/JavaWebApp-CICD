pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        APP_NAME = 'java-web-app'
        DEPLOY_HOST = 'YOUR_APP_SERVER_PUBLIC_IP'
        DEPLOY_USER = 'ubuntu'
        DEPLOY_DIR = '/home/ubuntu/javawebapp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn -B clean verify'
            }
        }

        stage('Deploy to Cloud Server') {
            steps {
                sshagent(credentials: ['ec2-deploy-key']) {
                    sh '''
                      set -e
                      mkdir -p ~/.ssh
                      chmod 700 ~/.ssh
                      # For a lab only: preferably pre-verify and pin the host key.
                      ssh-keyscan -H "$DEPLOY_HOST" >> ~/.ssh/known_hosts
                      ssh "$DEPLOY_USER@$DEPLOY_HOST" "mkdir -p $DEPLOY_DIR"
                      scp target/${APP_NAME}.jar "$DEPLOY_USER@$DEPLOY_HOST:$DEPLOY_DIR/app.jar"
                      ssh "$DEPLOY_USER@$DEPLOY_HOST" "sudo systemctl restart javawebapp"
                      ssh "$DEPLOY_USER@$DEPLOY_HOST" "sudo systemctl is-active --quiet javawebapp"
                      curl --fail --retry 10 --retry-delay 3 "http://$DEPLOY_HOST:8080/api/health"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD completed: application deployed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage console output.'
        }
    }
}
