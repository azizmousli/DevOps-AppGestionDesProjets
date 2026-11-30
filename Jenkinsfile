pipeline {
    agent any
    tools {
        jdk 'JDK21'
        maven 'M3'
    }
    triggers {
        pollSCM('H/2 * * * *')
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
        stage('Package') {
            steps {
                dir('backend') { sh 'mvn -B package -DskipTests' }
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }
    }
    post {
        always { sh 'docker rm -f ci-mysql || true' }
    }
}
Rédiger
Écrire à Ahlem Kaabi
