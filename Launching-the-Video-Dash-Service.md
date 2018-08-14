To start the Video Dash Service in your Kubernetes cluster, you will need to have a NSF server that will provide your video files. 

Also, on each node that will run the service, you should install the package:

`$ sudo apt-get install nfs-common`

The configuration of the ip and directory's location on this server is done on the file: [video-dash-resources.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/video-dash-files/video-dash-resources.yaml). 

After make the ajusts on this file, you will need to run:

`$ kubectl apply -f video-dash-resources.yaml`

on your kubernetes [cluster already up and running](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Configuring-Kubernetes-Cluster).

To delete the kubernetes resources you may execute the file: [destroy_video-dash.sh](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/video-dash-files/destroy_video-dash.sh)

`$ sh destroy_video-dash.sh`