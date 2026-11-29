pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'ls -la'
            }
        }

        stage('Hello') {
            steps {
                echo 'Hello from Jenkins - Day 11 pipeline is running!'
                sh 'python3 --version || python --version'
            }
        }

        stage('Build') {
            steps {
                echo 'Building: compiling the app and its tests.'
                sh 'python3 -m py_compile app.py test_app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing: running the app tests.'
                sh 'python3 -m unittest -v'
            }
        }

        stage('Build Image') {
            steps {
                echo 'Building: Docker image my-app:day11.'
                sh 'docker build -t my-app:day11 .'
            }
        }

        stage('Push Image') {
            steps {
                echo 'Pushing: tagging the day11 image and pushing it to Docker Hub.'
                withCredentials([usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'DOCKER_HUB_USER', passwordVariable: 'DOCKER_HUB_PASS')]) {
                    sh '''
                        echo "$DOCKER_HUB_PASS" | docker login -u "$DOCKER_HUB_USER" --password-stdin
                        docker tag my-app:day11 "$DOCKER_HUB_USER/my-app:day11"
                        docker push "$DOCKER_HUB_USER/my-app:day11"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying: applying the Kubernetes YAML and rolling out my-app:day11.'
                sh '''
                    kubectl apply -f k8s/configmap.yaml -f k8s/secret.yaml
                    kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
                    kubectl rollout status deployment/my-app --timeout=120s
                    kubectl get pods,svc
                '''
            }
        }
    }

    post {
        always {
            echo 'Day 11 pipeline finished.'
        }
        success {
            echo 'Day 11 pipeline is green: build, tests, Docker Hub push and Kubernetes deploy passed.'
        }
        failure {
            echo 'Day 11 pipeline went red: check the Build, Test, Build Image, Push Image or Deploy stage above.'
        }
    }
}
