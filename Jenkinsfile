pipeline {
agent any
stages {
stage('Build Maven') {
steps {
bat 'mvn clean package'
}
}
stage('Deploy Production') {
when {
branch 'main'
}
steps {
echo 'Deploying to Production'
}
}
stage('Deploy Staging') {
when {
branch 'develop'
}
steps {
}
}
}
}
echo 'Deploying to Staging
