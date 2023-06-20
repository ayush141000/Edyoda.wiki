steps to troubleshoot if application is not reachable at the port :
* Check the status of the application pods. I would use the kubectl get pods command to check the status of the application pods. If the pods are in a running state, then the application is running and listening on port 8000.
* Check the NodePort service. I would use the kubectl get services command to check the status of the NodePort service. If the service is in a running state and the port is exposed, then the application should be accessible on the specified port.
* Check the firewall. I would check the firewall to make sure that the port is not blocked.
* Check the network. I would check the network to make sure that the application pods are able to communicate with each other.
* Check the application code. I would check the application code to make sure that it is listening on the correct port and that it is not throwing any errors.
* Use the kubectl logs command to view the logs for the application pods. This can help you to identify any errors that are occurring.
* Use the kubectl describe pod command to get more detailed information about the application pods. This can help you to identify any configuration issues.