# Vault Developer Toolbox

## Architecture
![Toolbox Architecture](https://github.com/veeva/Vault-Developer-Toolbox/blob/main/uploads/ToolboxArchitecture.png)
- The Chrome extension consists of a React application built using Webpack.
- The AWS Lambda backend consists of a Java program containing our open-source Vault Data Tools project.
- Long-running jobs (e.g. Vault Data Tools "Count" or "Delete" actions) are run asynchronously via the AWS Lambda function.
All other Vault REST API calls are made directly from the browser.

## Development

### AWS Infrastructure
The Vault Developer Toolbox backend runs on AWS, which Veeva hosts for the public Chrome extension.
Instructions for replicating the AWS infrastructure are below.

#### Create IAM Role
1. In the [AWS IAM console](https://console.aws.amazon.com/iam/), click <b>Roles</b> in the menu on the left hand side of 
the page
2. Click <b>Create role</b>
3. Select <b>Lambda</b> as the use case, then click <b>Next</b>
4. Add the following AWS managed permission policies:
   * AWSLambdaBasicExecutionRole
   * AWSLambdaRole
5. Click <b>Next</b>, enter a role name (e.g. vault-developer-toolbox-role), then click <b>Create role</b>

#### Create Lambda Function
1. In the [AWS Lambda console](https://console.aws.amazon.com/lambda/), click <b>Create function</b>
2. Set the following:
    * Enter a function name (e.g. vault-developer-toolbox-lambda)
    * For Runtime, enter Java 11
    * Under the <b>Change default execution role</b> dropdown, select <b>Use an existing role</b> and select the IAM role
you created above.
3. Click <b>Create function</b>
4. In the <b>Runtime settings</b> section, set the <b>Handler</b> to ```com.veeva.vault.handlers.LambdaHandler::handleRequest```
5. In the <b>Code source</b> section, click <b>Upload from .zip or .jar file</b>, then select the current JAR in the 
backend folder of this repo (e.g. ```backend/vault-developer-toolbox-23.3.0.jar```)
6. On the <b>Configuration</b> tab in the <b>General configuration</b> section, set the <b>Timeout</b> to 15 minutes.
7. On the <b>Configuration</b> tab in the <b>Environment variables</b> section, set the following:
    * <b>Key</b>: ```LOG_LEVEL```, <b>Value</b>: ```INFO```

#### Create API Gateway
1. In the [AWS API Gateway console](https://console.aws.amazon.com/apigateway/), click <b>Create API</b>
2. Select the <b>HTTP API</b> option and click <b>Build</b>
3. Click <b>Add integration</b>, choose <b>Lambda</b> from the drop-down, then choose the Lambda function you created in the steps above.
4. Enter an API name (e.g. vault-developer-toolbox-api-gateway), then click <b>Review and create</b>, then <b>Create</b>
5. Within the API Gateway, navigate to the <b>Develop</b> section, click the <b>CORS</b> sub-section, then set the following:
    * <b>Access-Control-Allow-Origin</b>: ```*```
    * <b>Access-Control-Allow-Headers</b>: ```accept```, ```authorization```, ```content-type```, ```access-control-allow-origin```
    * <b>Access-Control-Allow-Methods</b>: ```*```
6. Within AWS, navigate back to the Lambda function you created above, go to the <b>Triggers</b> section of the 
<b>Configuration</b> tab, and record the API endpoint value for the API Gateway you just created (e.g. 
```https://{API_ID}.execute-api.{AWS_Region}.amazonaws.com/{ROUTE}```). This is needed for the Frontend Development section below.

***
### Frontend Development
The frontend is a React application packaged inside a Chrome extension. To extend or modify the frontend code, developers can:
1. Clone the repository
2. Navigate to the ```frontend``` folder in a terminal
3. Run ```npm install```
4. In the ```frontend/.env``` file, change the value of the ```DEVELOPER_TOOLBOX_LAMBDA_URL``` variable to the API Gateway endpoint
   you created in the above infrastructure steps (e.g. ```https://{API_ID}.execute-api.{AWS_Region}.amazonaws.com/{ROUTE}```)
5. Open the frontend folder in your preferred code editor and modify the code as desired
6. Run ```npm run build```, which will compile and package the updated extension into the ```frontend/dist``` folder
7. Load the updated ```dist``` folder locally into Chrome to test your changes (see: [Load an unpacked extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked))

***
### Backend Development

To self-host the current backend without making any code changes, developers can simply upload [the public repository's JAR](https://github.com/veeva/Vault-Developer-Toolbox/blob/main/backend/vault-developer-toolbox-23.3.0.jar) as 
the code for the AWS Lambda function created in the Infrastructure section above (step #5 in "Create Lambda Function").

To extend or modify the backend code, developers can:
1. Clone the repository
2. [Download](https://maven.apache.org/download.cgi) and [install](https://maven.apache.org/install.html) Maven, if not already installed
3. Load the ```backend``` folder in your preferred code editor
4. Modify the code as desired
5. Run the ```maven package``` goal, which will compile the updates to the ```vault-developer-toolbox-{current_version}.jar``` file within the ```backend/target``` folder
6. In AWS, upload the new JAR as the source code for your Lambda function
