pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Stage 1: Build'
                echo 'Task: Compile source code and package the application into an executable artifact.'
                echo 'Tool: Apache Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2: Unit and Integration Tests'
                echo 'Task: Run unit tests to verify individual functions and integration tests to verify components work together.'
                echo 'Tools: JUnit (unit testing) and Postman / REST Assured (integration testing)'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Stage 3: Code Analysis'
                echo 'Task: Analyse source code for bugs, code smells, and adherence to industry coding standards.'
                echo 'Tool: SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Stage 4: Security Scan'
                echo 'Task: Scan source code and third-party dependencies for known security vulnerabilities.'
                echo 'Tool: OWASP Dependency-Check (or Snyk)'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5: Deploy to Staging'
                echo 'Task: Deploy the packaged application to a staging environment for pre-release testing.'
                echo 'Tool: AWS EC2 (via SSH / AWS CLI)'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6: Integration Tests on Staging'
                echo 'Task: Execute automated integration and end-to-end tests against the staging server to simulate production behaviour.'
                echo 'Tool: Selenium (or Cypress)'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Stage 7: Deploy to Production'
                echo 'Task: Release the verified application build to the live production server.'
                echo 'Tool: AWS EC2 (via AWS CodeDeploy / SSH)'
            }
        }
    }
}
