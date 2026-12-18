pipeline {
    agent any
    
	triggers{
		pollSCM('* * * * *')
	}

    parameters {

    choice(
        name: 'BROWSER',
        choices: [
            'Chrome',
            'Firefox',
            'Safari',
            'Edge'
        ],
        description: 'Select Browser'
    )

        choice(
            name: 'URL',
            choices: ['https://www.saucedemo.com/','https://www.google.com','https://www.facebook.com/'],
            description: 'Enter application URL'
            
        )
    }

    stages {
     stage('Framework_ST') {
            steps {
                script {
                    build job: 'Framework_ST'
                }
            }
        }
        
        stage('Framework_RT') {
            steps {
                script {
                    build job: 'Framework_RT',
                    parameters: [
						string(
                                name: 'BROWSER',
                                value: params.BROWSER
                            )
					]
                }
            }
        }
    }
}