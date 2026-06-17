pipeline{

agent any 

tools{
gradle 'Gradle'
jdk 'JDK'
}

stages{
stage('Checkout'){
steps{
git branch : 'main', url : 'https://www.github.com/parsh1002/GradleProg.git'
}
}
stage('Build'){
steps{
sh './gradlew :app:build'
}
}
stage('Test'){
steps{
sh './gradlew :app:test'
}
}
stage('Run Application'){
steps{
sh './gradlew :app:run'
}
}
}
post{
success{
echo 'Build success'
}
failure{
echo 'build failed'
}
}
}

