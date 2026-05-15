Pipeline {
	agent any
	
	tools{
		jdk 'JDK21'
	}
	
	environment{
		APP_NAME = 'api-rest-persona-jenkins'
		MAVEN_OPTS = '-Xmx1024m'
	}
	
	stages{
		stage('Checkout'){
			echo 'Clonanado repositorio desde Github...'
			checkout scm
		}
	}
	
	stage('Validar Maven Wrapper'){
		steps{
			echo 'Validando Maven Wrapper...'
			sh 'chmod +x mvnw'
			sh './mvnw -version'
		}
	}
	
	stage('limpiar Proyecto'){
		steps {
			echo 'Ejecutando clean...'
			sh './mvnw clean'
		}
	}
	
	stage('Compilar Aplicación'){
		steps {
			echo 'Compilando Proyecto Spring boot...'
			sh './mvnw compile'
		}
	}
	
	stage('Pruebas Unitarias'){
		steps{
			echo 'Ejecutando pruebas Unitarias...'
			sh './mvnw test -DskipTest'
		}
	}
	
	stage('Pruebas de Integración'){
		steps{
			echo 'Ejecutando Pruebas de Integraión...'
			sh './ mvnw verify -DskipTest'
		}
	}
	
	stage('Empaquetar JAR'){
		steps{
			echo 'Generando artefacto JAR...'
			sh './mvnw package -DskipTest'
		}
	}
	
	stage('Validar Artefacto'){
		steps{
			echo 'Mostrando Archivos Generados...'
			sh 'ls -lh target/'
		}
	}
	
	post{
		success{
			echo 'Pipeline ejecutando correctamente.'
		}
		
		failure{
			echo 'El pipeline fallo'
		}
		
		always{
			echo ' Fin de ejecución Jenkins.'
		}
	}
}