pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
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
        stage('Deploy to App VM') {
            steps {
                sshagent(credentials: ['gce-ssh']) {
                    sh '''
                        echo "Deploying with systemd..."
                        
                        # CHANGE [YOUR_APP_VM_IP] to your App VM External IP
                        
                        ssh -o StrictHostKeyChecking=no aryan@35.244.20.133  "mkdir -p /home/aryan/app"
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
