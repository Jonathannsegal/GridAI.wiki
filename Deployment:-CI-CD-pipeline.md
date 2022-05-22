## Deployment Pipeline

Our project utilized an extensive pipeline for code standard enforcement, testing, and deployment. The pipeline consists of six steps: Build, Analysis, Lint, Security, Test, and Deploy. Each of these steps is run to ensure that the code we write complies with best practices and runs on deployment. Walking through each of the stages, the build stage builds the frontend as this is a dependency for other stages. The Analysis runs mypy and Flake8 on all of the Python services. Mypy ensures that our application is statically typed, and it performs standard syntax checking; Flake8 enforces our style guide, which is set to the default styling for Flake8. Next, the linting stage goes through with ESlint for the frontend service enforcing Google standard linting guide; for the Python services, we use Pylint with the default style guide; and isort is then run to enforce proper sorting of imports on each service. Next, the safety stage runs the ‘safety check’ command on the Python services to check for vulnerabilities. For testing, in addition to running unit tests and uploading their results to GitLab, we also go through each service, check if any environment variables are written in plain text, and stop deployment if any are found.

![Screen_Shot_2022-05-02_at_12.39.09_PM](uploads/1a140ba1f97e343e967a408cfa1cd628/Screen_Shot_2022-05-02_at_12.39.09_PM.png)

The pipeline is run for these stages on each branch, and then if all tests have passed, the branch becomes mergeable to main. For each pipeline run, only the service that has been edited will be run which decreases the amount of time required to wait for the pipeline to finish running. Once merged to main, the pipeline is run again but with the addition of the deployment stage. This will create a containerized instance of the service, inject environment variables, and upload this to Google Cloud Run. After deployment, the URLs and status of each service can be seen in the Environments tab of GitLab.

![Screen_Shot_2022-05-02_at_12.39.34_PM](uploads/54a66a728730a1c54afb0189628ec91b/Screen_Shot_2022-05-02_at_12.39.34_PM.png)

Having a CI/CD pipeline does a few nice things for development. Once the pipeline was implemented, we did not need to mess with updating the deployments, as when our code was merged with main, our deployment would be automatically updated for us. Another aspect of this was the enforcement of best practices due to the Analysis and Lint stages. The pipeline also allowed us to determine code coverage percentages and pinpoint what code was left untested. This was configured within GitLab and displayed in merge requests.

## Environment Variables

The pipeline also allowed for the secure storage of environment variables for services we used such as Google Cloud, Mapbox, Influx, Neo4j, etc. Instead of leaving these in our code, we abstracted them, and now they are injected during deployment. The configurations of these vary from service to service, but overall when running locally, a .env file should contain the variables for the services that are needed. This should be provided by whoever is running the service, and the application should be architected such that a new or existing account is handled properly.

![Screen_Shot_2022-05-02_at_12.40.03_PM](uploads/955596c823375574dd3577860425787c/Screen_Shot_2022-05-02_at_12.40.03_PM.png)

Currently, we are using 17 environment variables to secure our application. These can be found in the screenshot above. Once an application is configured to find a given environment variable, adding one into GitLab should allow the pipeline to inject it during deployment.

## Google Cloud Integration

Deploying to Google Cloud was a big part of the pipeline that we built, and the following are the steps we took on how to configure this. For each of our services, we have Dockerfiles which contain the correct parameters to containerize each service. Encapsulating each service in containers is important due to Google Cloud Run's Linux instance requirement. See Code Appendix II for an image of a sample Dockerfile. Once this setup is done, we need the environment variables set for a given Google Cloud Account. To do this, you need to create a Google Cloud account following the instructions here: https://cloud.google.com/apigee/docs/hybrid/v1.1/precog-gcpaccount. Then to allow GitLab access to this, you need to make a service account with the properties shown in the image below.

![Screen_Shot_2022-05-02_at_12.40.29_PM](uploads/81a4791bb17acd72299b3ea76ceeeb3b/Screen_Shot_2022-05-02_at_12.40.29_PM.png)

There are also a few APIs that you need to enable on your account: Cloud Run API and Cloud Build API. After this configuration, you need to take the service keys you generated after making the service worker and add those to the GitLab environment variables, as shown in the image below.

![Screen_Shot_2022-05-02_at_12.41.04_PM](uploads/5d077de5eb661a61b01d73c679bf1ec3/Screen_Shot_2022-05-02_at_12.41.04_PM.png)

Once all of this is configured, and the pipeline is run, the services should be deployed on the account used.


https://console.cloud.google.com/home/dashboard?authuser=1&project=gridai&supportedpurview=project