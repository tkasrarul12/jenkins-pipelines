pipeline {
    agent any
    stages {
        stage('file') {
            steps {
                sh 'mkdir folder'
            }
        }
        stage('git') {
            steps {
                git url:"https://github.com/tkasrarul12/playbook.git", branch:"masterp"
            }
        }
    }
    
}
