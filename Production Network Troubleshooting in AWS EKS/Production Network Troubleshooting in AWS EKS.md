Production Network Troubleshooting in AWS EKS:
==============================================

* When an application cannot communicate with another application, identify whether the issue is in Kubernetes, AWS networking, or the application itself.

<img width="992" height="853" alt="image" src="https://github.com/user-attachments/assets/3b6d78f1-9d84-41d3-9675-1280fa0f4528" />

Follow the troubleshooting sequence:
------------------------------------

Don't randomly restart Pods or nodes. Follow this order.

Step 1 — Check Pod status and IP addresses

    kubectl get pods -A -o wide

Check:

    - Are both Pods running?
    - What are their Pod IP addresses?
    - Are they running on the same node or different nodes?

If a Pod is not running, inspect its events first.

    kubectl describe pod <pod-name> -n production

Step 2 — Check Service and EndpointSlices

    kubectl get svc -n production
    kubectl get endpointslice -n production

Why?

A Service can exist even when it has no healthy backend endpoints.

For example:

    - Service exists.
    - Selector is incorrect.
    - No Pods match the selector.
    - EndpointSlice has no usable endpoints.
This can cause Service connectivity problems.


Step 3 — Test DNS resolution

    kubectl exec -it frontend-pod -n production -- \
      nslookup backend-service.production.svc.cluster.local


Interpretation:

    - DNS resolves: The name was resolved to an address.
    - DNS fails: Investigate CoreDNS, DNS configuration and egress NetworkPolicy.
Remember: DNS resolution does not prove the backend application is reachable.

<img width="981" height="607" alt="image" src="https://github.com/user-attachments/assets/bdd3e0f0-3d5e-4ef8-8b2a-32f8bb2c31dc" />

<img width="1038" height="818" alt="image" src="https://github.com/user-attachments/assets/e9a33cbe-650e-4222-a978-57a24b88b953" />

<img width="755" height="727" alt="image" src="https://github.com/user-attachments/assets/2d0ec212-0533-4e1b-8dac-37fdd6be8a2a" />

<img width="1065" height="652" alt="image" src="https://github.com/user-attachments/assets/06f4f03b-a059-4e08-a4c7-5c3f970e54ff" />

Possible areas include AWS Security Groups, NACLs, VPC routing and the return traffic path.


Step 7 — Investigate AWS networking
Now investigate the AWS layer.

A. Check worker-node ENIs and Security Groups

    aws ec2 describe-instances \
      --instance-ids <instance-id> \
      --query 'Reservations[].Instances[].NetworkInterfaces[].{ENI:NetworkInterfaceId,SGs:Groups[*].GroupId,Subnet:SubnetId}'


Inspect Security Group rules:

    aws ec2 describe-security-groups \
      --group-ids <sg-id>

Inspect subnet NACLs

    aws ec2 describe-network-acls \
      --filters Name=association.subnet-id,Values=<subnet-id>

Check VPC routes

    aws ec2 describe-route-tables \
      --filters Name=vpc-id,Values=<vpc-id>

