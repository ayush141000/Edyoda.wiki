Steps to update container's image using deployment controller

* Update the image name in the deployment manifest.
* Run the following command to update the deployment (Assume file name is deployment.yaml):
      kubectl apply -f deployment.yaml
* Kubernetes will now start a rolling update of the deployment. This means that it will create new pods with the new image, and then gradually replace the old pods with the new ones

Please find below image version changes in yaml file:

`apiVersion: apps/v1`
`kind: Deployment`
`metadata:`
  `name: my-app`
`spec:`
  `replicas: 1`
  `selector:`
    `matchLabels:`
      `app: my-app`
  `template:`
    `metadata:`
      `labels:`
        `app: my-app`
    `spec:`
      `containers:`
      `- name: my-app`
        `**image: my-app:1.0.0**`    (Let suppose new image version is 1.0.2 then just simply change imgae: my-app:1.0.2)

Once you have updated the image name, you can run the kubectl apply command to update the deployment. Kubernetes will then start the rolling update process

