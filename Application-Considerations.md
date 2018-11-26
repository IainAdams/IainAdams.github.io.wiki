## HTTP/HTTPS
Use ${http.port} and ${https.port} to define the ports. CloudHub will automatically assign these to 80 and 443 respectively. For local development, add them to the properties file (mule-app.properties or similar).

## Secure Properties
Safely hidden application properties (via CloudHub Runtime Manager) are a separate feature and concept from encryted Mule application properties that are stored in Secure Configuration Properties files.

To create safely hidden application properties:
1. Inside the Mule application’s mule-artifact.json file, list the property names you wish to safely hide under the secureProperties key as a comma separated array. 

    `
    "secureProperties": ["password", "birthdate"],
    `

When used in combination with the Secure Property Placeholder, add the placeholder key in the secureProperties. This means that it can be entered at runtime through the cloudhub UI. Also, add the names of the secure properties themselves as this allows the values to be updated once deployed without having to create recrypted versions that need deploying again.

## Batch

When using CloudHub Fabric, Batch jobs only run on a single worker at a time, and cannot be distributed across multiple workers. If mule restarts in the same deployment, the status will persist and batch will continue processing. If the entire application is updated or redeploying while batch is running, the rest of the batch job will not continue. The main solution for persistent batch jobs in CloudHub is to use Cloud Object Store.
