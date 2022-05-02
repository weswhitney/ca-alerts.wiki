# ca-alerts

This is the serverless lambda function for polling (currently weather API) for alerts that we will push to the mobile app when determined. I started with the chron example from the serverless [docs](https://github.com/serverless/examples/tree/master/aws-node-scheduled-weather).

## purpose

This serverless function will poll whichever API we determine in order to determine if and when we want to send an awareness alert. If there is an alert returned from the API we're polling then we want to send a push notification out to ca users so that they can be aware of high demand on the energy and decide if they want to take action in order to help out.

