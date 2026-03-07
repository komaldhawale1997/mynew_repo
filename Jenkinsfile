pipeline {
    agent any
    
    tools {
        jdk 'jdk17'
        maven 'maven3'
    }
    
    stages {   
        stage('Compile') {
            steps {
        echo'mvn compile '
            }
        }
        
        stage('Test') {
            steps {
               echo 'mvn test'
            }
        }
        
        stage('Build') {
            steps {
          echo 'mvn package'
            }
        }
    }
}
