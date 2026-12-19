pipeline {
    agent any 
        stages {
            stage("Get code"){
                steps{
                    git branch: 'main', url: 'https://github.com/pseudo142005/project2.git'
                }
            }
            stage("Build docker image") {
                steps {
                    sh "docker build -t pseudo14/project2:${BUILD_NUMBER} ."
                }
            }
            stage('Login to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: '68e32c43-38c4-4d21-9fcd-233424458a58', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                        sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin"
                    }
                } 
            }   
        }  
            stage("Push image to docker hub"){
                steps{
                    sh "docker push pseudo14/project2:${BUILD_NUMBER}"
                }
            }
	    
            stage("Update deployment to minikube"){
                steps{
                    sh "kubectl set image deployment proj2 project2=pseudo14/project2:${BUILD_NUMBER}"
                }
            }
        }
    }
