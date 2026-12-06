pipeline {
    agent any
    tools {
        jdk 'JDK21'
        maven 'M3'
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    environment {
        DOCKERHUB_USER = '<your_dockerhub_user>'
        BACKEND_IMAGE  = "${DOCKERHUB_USER}/gestionprojets-backend"
        FRONTEND_IMAGE = "${DOCKERHUB_USER}/gestionprojets-frontend"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Start test DB') {
            steps {
                sh 'docker rm -f ci-mysql || true'
                sh 'docker run -d --name ci-mysql -p 3307:3306 -e MYSQL_ROOT_PASSWORD=root mysql:8.0'
                sh 'timeout 120 sh -c "until docker exec ci-mysql mysqladmin ping -h127.0.0.1 -uroot -proot --silent; do sleep 3; done"'
            }
        }
        stage('Test') {
            environment {
                SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3307/test_db?createDatabaseIfNotExist=true'
            }
            steps {
                dir('backend') { sh 'mvn -B clean test' }
            }
            post {
                always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' }
            }
        }
        stage('SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gestionprojets-backend -Dsonar.projectName=gestionprojets-backend'
                    }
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
        stage('Package') {
            steps {
                dir('backend') { sh 'mvn -B package -DskipTests' }
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t $BACKEND_IMAGE:$BUILD_NUMBER -t $BACKEND_IMAGE:latest ./backend'
                sh 'docker build -t $FRONTEND_IMAGE:$BUILD_NUMBER -t $FRONTEND_IMAGE:latest ./frontend'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $BACKEND_IMAGE:$BUILD_NUMBER'
                    sh 'docker push $BACKEND_IMAGE:latest'
                    sh 'docker push $FRONTEND_IMAGE:$BUILD_NUMBER'
                    sh 'docker push $FRONTEND_IMAGE:latest'
                }
            }
        }
    }
    post {
        always {
            sh 'docker rm -f ci-mysql || true'
            sh 'docker logout || true'
        }
    }
}
