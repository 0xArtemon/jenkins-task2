def jobName = env.JOB_NAME
pipeline {
    agent any
    environment {
        APP_PORT = '9090'
    }
    stages {
        stage('Build') {
            steps {
                echo "Start build ${jobName}"
                sh 'mvn -B package -DskipTests'
                stash includes: 'target/*.war', name: 'war_file'
            }
        }
        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    agent any
                    options {
                        timeout(time: 60, unit: 'SECONDS')
                    }
                    steps {
                        echo "Start app"
                        unstash 'war_file'
                        script {
                            try {
                                dir("target") {
                                    sh 'java -jar contact.war'
                                }
                            } catch (Throwable e) {
                                echo "Caught ${e.toString()}"
                                currentBuild.result = 'SUCCESS'
                            }
                        }
                    }
                }
                stage('Running Test') {
                    steps {
                        sleep 30
                        echo "Start test"
                        sh 'mvn -B test -Dtest=RestIT'
                    }
                }
            }
        }
    }
}
