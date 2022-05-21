# ca-alerts

## overview
Our energy awarness application is a mobile app that users will sign up for in order to receive push notifications when there is heavy usage on the energy grid and it would be nice for people (users of the grid) to respond to this by reducing the amount of energy they currently using if possible. The backend for this app is cloud native and serverless. We are using a Lambda function to poll, currently, a weather API that returns current weather alerts for the Denver, Colorado USA area. This function is triggered by an AWS Eventbridge event bus scheduled to trigger every hour.
This is the push notification repo for the code that runs in the AWS Lambda called ca-pusher-dev-push.

This is the serverless lambda function for polling (currently weather API) for alerts that we will push to the mobile app when determined. I started with the chron example from the serverless [docs](https://github.com/serverless/examples/tree/master/aws-node-scheduled-weather).

## purpose

This serverless function will poll whichever API we determine in order to decide if we want to send an awareness alert. If there is an alert returned from the API we're polling then we want to send a push notification out to ca users so that they can be aware of high demand on the energy and decide if they want to take action in order to help out.

