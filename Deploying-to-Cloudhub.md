## Deploying to CloudHub
You can deploy to CloudHub through:
* Anypoint Studio (right click > Anypoint Platform > Deploy to CloudHub)
* Runtime Manager
* CloudHub API
* CloudHub CLI
* Mule Maven Plugin

### Moving from Sandbox to an Environment
From Runtime Manager - select, 'Get From Sandbox'.

**Note**: To avoid domain name conflict, an application with the same name cannot be deployed in two environments at the same time. Modify the application’s name slightly to deploy it to another environment.


### Naming
Application names must be unique as they share the same domain (http://myapplicationdomain.cloudhub.io).

**Note**: With the CloudHub dedicated load balancer, you can then optionally implement mapping rules to set your application’s public URL to any other path you choose, as long as you own the domain.

### Region
You can deploy workers to specific regions for global APIs.
**Note**: Workers deployed to EU or Asia/Pacific have additional domain names: http://myapplicationdomain.eu.cloudhub.io or au.cloudhub.io.

### No. of Workers
When deploying an application with more than one worker, CloudHub automatically load-balances any incoming traffic across your allocated workers. 

### Worker Sizes
You can select the number of vCores (and associated memory) for your worker from 0.1 vCores to 16. Each worker has 8GB of storage with additional storage for workers > 1 vCore. Access additional storage at /tmp. 
**Note**: Applications with fractional vCores (0.1 / 0.2) are able to burst to higher CPU to manage infrequent large requests or startup.

### Persistent Queues
Persistent queues protect against message loss and allow you to distribute workloads across a set of workers.
**Note**: Persistent Queues use Amazon SQS. If you are using batch, you must change the default message visibility times to prevent messages being read multiple times.

### Properties
You can manage system properties using the properties tab in name=value format. These will override any properties defined in the property placeholders.

### Static IPs
You can assign static IPs for a region. By default, the number of static IPs allocated to your organization is equal to twice the number of production vCores in your subscription.

