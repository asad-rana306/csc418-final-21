pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        APP_NAME   = 'shopcalc-21'
        APP_PORT   = '8021'
        REG_NO     = 'SP23-BSE-021'
        IMAGE_TAG  = "shopcalc-21:${env.BUILD_NUMBER}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Image Build') {
            steps {
                sh "docker build -t ${IMAGE_TAG} ."
            }
        }

        stage('Approve Deploy') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy ${IMAGE_TAG} to port ${APP_PORT}?", ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} \
                        --restart unless-stopped \
                        -e REG_NO=${REG_NO} \
                        -p ${APP_PORT}:8080 \
                        ${IMAGE_TAG}
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh """
                    sleep 3
                    R1=\$(curl -sf http://localhost:${APP_PORT}/score?x=5 | tr -d '[:space:]')
                    R2=\$(curl -sf http://localhost:${APP_PORT}/score?x=10 | tr -d '[:space:]')
                    echo "score(5)=\$R1, score(10)=\$R2"
                    test "\$R1" = "33" || { echo "FAIL: expected 33, got \$R1"; exit 1; }
                    test "\$R2" = "58" || { echo "FAIL: expected 58, got \$R2"; exit 1; }
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Build #${env.BUILD_NUMBER} (${IMAGE_TAG}) deployed and passed smoke tests."
        }
        failure {
            echo "FAILURE: Build #${env.BUILD_NUMBER} failed. Check stage logs; previous container kept if failure occurred before Deploy."
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
