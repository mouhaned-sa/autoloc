pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK17'
    }

    environment {
        // Credential Jenkins (Username with password) du compte Docker Hub de Mouhaned :
        // utilisateur Docker Hub + access token. Fournit DOCKERHUB_USR et DOCKERHUB_PSW.
        DOCKERHUB = credentials('dockerhub-mouhaned')
        IMAGE_REPO = 'autoloc-api'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }

        stage('Tests') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t "$DOCKERHUB_USR/$IMAGE_REPO:$IMAGE_TAG" -t "$DOCKERHUB_USR/$IMAGE_REPO:latest" .'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'printf "%s" "$DOCKERHUB_PSW" | docker login --username "$DOCKERHUB_USR" --password-stdin'
                sh 'docker push "$DOCKERHUB_USR/$IMAGE_REPO:$IMAGE_TAG"'
                sh 'docker push "$DOCKERHUB_USR/$IMAGE_REPO:latest"'
            }
            post {
                always {
                    sh 'docker logout'
                }
            }
        }
    }
}
