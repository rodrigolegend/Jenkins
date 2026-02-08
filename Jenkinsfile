pipeline {
    agent any
    
    stages {
        stage('Compile') {
            steps {
                // Dar permisos de ejecución al wrapper (por si acaso)
                sh 'chmod +x mvnw'
                // Compilar el proyecto saltando tests para la demo
                sh './mvnw clean package -DskipTests'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                // Construir la imagen
                sh 'docker build -t mi-app-universidad .'
            }
        }
        
        stage('Deploy') {
            steps {
                // Limpiar contenedor anterior (el || true evita error si no existe)
                sh 'docker rm -f contenedor-universidad || true'
                // Correr el nuevo contenedor en el puerto 80 (mapeado al 8080 interno)
                // Usamos --restart always por si se reinicia el servidor
                sh 'docker run -d --name contenedor-universidad -p 80:8080 mi-app-universidad'
            }
        }
    }
}