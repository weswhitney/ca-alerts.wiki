# ca-alerts

This is the serverless lambda function for polling (currently weather API) for alerts that we will push to the mobile app when determined.

## purpose

This serverless function will poll whichever API we determine in order to determine if and when we want to send an awareness alert. If there is an alert returned from the API we're polling then we want to send a push notification out to ca users so that they can be aware of high demand on the energy and decide if they want to take action in order to help out.

