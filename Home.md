# ca-alerts

## overview of entire application
A mobile app that will receive push notifications when there is heavy usage on the energy grid that allows people (users of the grid) to respond to this by reducing the amount of energy they currently using if possible.

The backend for this app is cloud native and serverless. We are using a Lambda function to poll an API for data that returns alerts for the Denver, Colorado USA area. The Lambda function is triggered by an AWS Eventbridge event bus scheduled to trigger every hour and subsequently publishes a message to AWS SNS with the alert message and title.

Another Lambda is invoked by this SNS message and pushes a notification out to the users.

## overview of this repo
This is the repo for the upstream polling Lambda that polls an API every hour for weather and publishes a message to AWS SNS.

### details
I started with the chron example from the serverless [docs](https://github.com/serverless/examples/tree/master/aws-node-scheduled-weather). The forecast function makes a fetch call to a weather API, then the alert message is parsed out of the response and passed into the SNS publish method using the API from the AWS-SDK.

### deployment
deployed to AWS Lambda through the serverless CLI

![diagram](https://drive.google.com/uc?export=view&id=1eE2Bx3bVQTTRaISyDK8Il3Vz1652Y_uM)
![arch-diagram](https://drive.google.com/file/d/1eE2Bx3bVQTTRaISyDK8Il3Vz1652Y_uM/view?usp=sharing)