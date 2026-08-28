pipeline {
    agent any
    environment {
        SONARQUBE = 'sonarqube'
        SCANNER = 'SonarScanner'
        SONAR_PROJECT_KEY = 'hello-python'
        SONAR_API_TOKEN = credentials('sonar-token')  // Jenkins secret
        
        // CHANGE THIS to your Jenkins VM External IP
        SONAR_HOST_URL = 'http://34.93.181.73:9000' 
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    // Changed to your GitHub repository
                    url: 'https://github.com/Aryan-Tanna/hello-python.git'  
            }
        }
        stage('Install & Run Tests') {
            steps {
                sh '''
                  echo "Installing dependencies..."
                  python3 -m pip install --upgrade pip
                  pip3 install --user -r requirements.txt
                  
                  echo " Running tests..."
                  python3 -m pytest -q
                '''
            }
        }
        stage('SonarQube Analysis (Async)') {
            steps {
                withSonarQubeEnv("${SONARQUBE}") {
                    withEnv(["PATH+SONAR=${tool SCANNER}/bin"]) {
                        sh '''
                          echo "Running SonarQube scan asynchronously..."
                          sonar-scanner \
                            -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                            -Dsonar.sources=. \
                            -Dsonar.host.url=$SONAR_HOST_URL \
                            -Dsonar.login=$SONAR_API_TOKEN \
                            -Dsonar.python.version=3.10
                        '''
                    }
                }
            }
        }
        stage('Deploy to App VM') {
            steps {
                sshagent(credentials: ['gce-ssh']) {
                    sh '''
                        echo "Deploying with systemd..."
                        
                        # Replaced 'aditidraut46' with 'aryan' 
                        # CHANGE [YOUR_APP_VM_IP] to your App VM External IP
                        
                        ssh -o StrictHostKeyChecking=no aryan@35.244.20.133 "mkdir -p /home/aryan/app"
                        scp -o StrictHostKeyChecking=no -r * aryan@35.244.20.133 :/home/aryan/app/
                        ssh -o StrictHostKeyChecking=no aryan@35.244.20.133  "
                          sudo systemctl daemon-reload &&
                          sudo systemctl restart flaskapp &&
                          sudo systemctl enable flaskapp
                        "
                        echo "Deployment complete. Check: curl http://35.244.20.133 :8080"
                    '''
                }
            }
        }
    }
}
