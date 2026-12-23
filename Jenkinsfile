pipeline {
    agent any

    // AJOUT : le nom de l'image
    environment {
        DOCKERHUB_USER = 'aliouthiam41'
        IMAGE = "${DOCKERHUB_USER}/senecompte"
    }

    stages {
        stage('Build') {
            steps {
                sh './mvnw -B clean compile'
            }
        }

        stage('Qualité') {
            parallel {
                stage('Tests unitaires') {
                    steps {
                        sh './mvnw -B test'
                    }
                    post {
                        always {
                            junit testResults: 'target/surefire-reports/*.xml',
                                  allowEmptyResults: true
                        }
                    }
                }
                stage('Checkstyle') {
                    steps {
                        echo 'Checkstyle skipped for this project'
                    }
                }
            }
        }

        stage('Package') {
            steps {
                sh './mvnw -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        // AJOUT : fabriquer la boîte et vérifier qu'elle démarre
        stage('Image Docker') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
                sh '''
                    NOM=senecompte-test-$BUILD_NUMBER
                    trap "docker rm -f $NOM" EXIT
                    docker run -d --name $NOM $IMAGE:$BUILD_NUMBER
                    for i in $(seq 1 30); do
                        if docker logs $NOM 2>&1 | grep -q "Started .* in .* seconds"; then
                            echo "Test de fumée OK"
                            exit 0
                        fi
                        sleep 2
                    done
                    docker logs $NOM
                    exit 1
                '''
            }
        }

        // AJOUT : publier la boîte
        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$BUILD_NUMBER
                        docker push $IMAGE:latest
                    '''
                }
            }
        }
    }

    // AJOUT : ce qui se passe à la fin
    post {
        always  { sh 'docker logout || true' }
        success { echo "Image publiée : ${IMAGE}:${BUILD_NUMBER}" }
        failure { echo 'Échec : lire la première erreur dans la console' }
    }
}