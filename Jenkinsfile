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
     stage('Sneha Job1') {
            steps {
                script {
                    build job: 'Job1'
                }
            }
        }
        
        stage('Job2') {
            steps {
                script {
                    build job: 'Job2',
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