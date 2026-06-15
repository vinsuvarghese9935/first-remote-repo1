pipeline {
    agent any

    environment {
        APP_NAME = 'pet-clinic-backend.jar'
    }

    stages {
        stage('Fetch Code') {
            steps {
                // Pulls latest changes from your Git repository
                git branch: 'main', url: 'https://github.com/vinsuvarghese9935/first-remote-repo1.git'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Compiling and packaging the Java application...'
                // Compiles code and generates a runnable .jar file
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying application to EC2 host...'
                script {
                    // 1. Stop the previous running version of the app to free up the port
                    sh "pkill -f ${APP_NAME} || true"
                    
                    // 2. Copy the newly built jar to a deployment folder
                    sh "cp target/*.jar /tmp/${APP_NAME}"
                    
                    // 3. Launch the application in the background (nohup prevents Jenkins from hanging)
                    sh "BUILD_ID=dontKillMe nohup java -jar /tmp/${APP_NAME} > /tmp/app.log 2>&1 &"
                }
            }
        }
    }
}
