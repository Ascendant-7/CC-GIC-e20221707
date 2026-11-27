# Cloud Lab 2 Submission — Load Balancer and Auto Scaling

- **Student name:** Ang Panha
- **Student ID:** e20221707
- **Learner Lab user name:** user5620100=ANG_PANHA
- **Date completed:** 26/11/2026

---

## Security groups

![LoadBalancerSecurityGroup](images/01-sg-load-balancer.png)

![LaunchTemplateSecurityGroup](images/02-sg-launch-template.png)

## Target group

![LoadBalancerTargetGroup](images/03-target-group.png)

![Health checks](images/04-health-checks.png)

## Application Load Balancer

![Load balancer list](images/05-load-balancer-list.png)

![Load balancer details](images/06-load-balancer-details.png)

## Launch template

![AutoScalingLaunchTemplate](images/07-launch-template.png)

## Auto Scaling group

![Auto Scaling groups](images/08-asg-list.png)

![Auto Scaling group details](images/09-asg-details.png)

## Load balancing test

![First request](images/10-browser-1.png)

![Second request, different host](images/11-browser-2.png)

## Simulated application failure

![Stopping httpd](images/12-stop-httpd.png)

![Target unhealthy or draining](images/13-target-unhealthy.png)

![New target healthy](images/14-target-replaced.png)

About how many minutes passed between stopping `httpd` and the new instance becoming healthy? a few minutes.

---

## Questions

1. Why does the page show a different host name when you refresh it? **another instance responds to the user decided by the load balancer.**

2. After you stopped `httpd`, the instance was still *running* in EC2, but the target group marked it *unhealthy*. What did the health check test, and why did the instance fail it? **the health check test if the HTTP protocol was usable on that instance, and since we manually stop the HTTP daemon, it naturally fails the health check.**

3. Who replaced the failed instance: the load balancer, the target group, or the Auto Scaling group? Explain the role of each one. **The Auto Scaling group replaces the failed instance as it is their purpose in this setup. The load balancer only balances the requests between instances, while the target group does the health check on each instances.**

4. With desired 2, minimum 2 and maximum 3, how many instances run normally? In what situation could there be 3? **only two normally runs, while a third slot is meant for initializing a new instance, while the other one is draining.**

5. The instances' security group allows HTTP from anywhere. How could you change it so that the instances accept HTTP **only** from the load balancer? **in the instances' security group, replace the inbound 0.0.0.0/0 HTTP with a source pointing to the load balancer's security group.**

## Problems and how I solved them (optional)

None.

## AI note (optional)

None.

## Clean up

- [x] `MyAutoScalingGroup` deleted and its instances terminated.
- [x] `AutoScalingLaunchTemplate` deleted.
- [x] `MyLoadBalancer` and `LoadBalancerTargetGroup` deleted.
- [x] Both security groups deleted.
