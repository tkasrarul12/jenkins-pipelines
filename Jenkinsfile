pipeline {
    agent any
    stages {
        stage('file') {
            steps {
                sh 'mkdir folder2'
            }
        }
        stage('git') {
            steps {
                git url:"https://github.com/tkasrarul12/playbook.git", branch:"masterp"
            }
        }
    }
    
}
