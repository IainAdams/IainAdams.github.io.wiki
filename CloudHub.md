## Resiliency

With CloudHub fabric, you can create multiple workers running the same application. Cloudhub ensures these are deployed to different DataCenters. Requests are forwarded across the workers on a round-robin basis.

CloudHub monitors workers and if it decides there has been a hardware or software failure it will auto restart the worker. IF the restart fails 5 times, it becomes a manual process to fix.
