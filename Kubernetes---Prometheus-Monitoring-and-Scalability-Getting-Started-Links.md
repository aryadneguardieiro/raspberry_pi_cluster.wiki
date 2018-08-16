Kubernetes orchestration getting started:

1. Official Kubernetes documentation for accessing the API: https://kubernetes.io/docs/tasks/administer-cluster/access-cluster-api/

2. Kubernetes Python Client Library (in order to update deployments to best fit the applications requirements): https://github.com/kubernetes-client/python/blob/master/examples/deployment_examples.py 

3. Limiting resources on Kubernetes: https://kubernetes.io/docs/tasks/administer-cluster/quota-api-object/

4. Creating a different scheduler: https://kubernetes.io/blog/2017/03/advanced-scheduling-in-kubernetes/

5. HTTP API Prometheus: https://prometheus.io/docs/prometheus/latest/querying/api/ 

        Example: $ curl http://192.168.2.69:8080/api/v1/query?query=up

6. Managing resources inside containers: https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/