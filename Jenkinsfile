pipeline { // Defines the entire pipeline
    agent any // Specifies that the pipeline can run on any available agent
    stages { // Contains all stages of the pipeline

        stage('Build') { // A single stage named 'Build'
            steps { // Contains the actions for this stage
                echo 'Building..' // Prints a message to the console
            }
        }

        stage('Test') { // A stage named 'Test'
            steps {
                echo 'Testing..' // In a real scenario, this would run tests, e.g., 'sh make check'
            }
        }

        stage('Deploy') { // A stage named 'Deploy'
            steps {
                echo 'Deploying....' // In a real scenario, this would deploy the application, e.g., 'sh make publish'
            }
        }
    }
}
