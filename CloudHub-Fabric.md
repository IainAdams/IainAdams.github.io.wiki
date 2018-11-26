CloudHub Fabric requires a CloudHub Enterprise or Partner account.

CloudHub Fabric allows for multiple workers to be created for a single application. Load is balanced across the workers. This provides horizontally scalability (up to 8 workers per application), and resiliency.

# Persistent Queues
Persistent Queues allow for:
* Inter worker communication.
* Guaranteed delivery of messages (e.g. in case 1 worker was to go down)
* You can enable data-at-rest encryption for all your persistent queues.
* Retention period is set by default to 4 days.
* Located in same region as the worker.

Internally, worker scaling and VM queue load balancing is implemented using Amazon SQS.

Object stores in your applications are also always stored persistently using Amazon SQS, even if you did not enable Persistent queues for your application.