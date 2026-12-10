# Cloud Lab 4 Submission — Amazon VPC

Copy this template to `cc-lab-YOUR_ID/lab4/README.md` in your own repository. Follow [the instructions](lab4-instruction.md). Put your screenshots in `lab4/images/` with the file names below.

- **Student name:** Ang Panha
- **Student ID:** e20221707
- **Learner Lab user name:** user5620100=ANG_PANHA
- **Date completed:** 10/12/2026

---

## VPC and internet gateway

![lab4-vpc](images/01-vpc.png)

![Internet gateway attached](images/02-internet-gateway.png)

## Public subnet

![Public subnet](images/03-public-subnet.png)

![Public route table](images/04-public-route-table.png)

![EC2 instance in the public subnet](images/05-ec2-public.png)

![Internet test from the public subnet](images/06-test-public.png)

## Private subnet

![Private subnet](images/07-private-subnet.png)

![NAT gateway](images/08-nat-gateway.png)

![Private route table](images/09-private-route-table.png)

![EC2 instance in the private subnet](images/10-ec2-private.png)

![Internet test from the private subnet](images/11-test-private.png)

---

## Questions

1. The VPC is `10.0.0.0/24` and the subnets are `10.0.0.0/25` and `10.0.0.128/25`. How many IP addresses does each block contain, and why do the two subnets not overlap? **Each block contains 128 IP, and they don't overlap because they are designated different blocks. 10.0.0.0/25 takes the block range: "10.0.0.0–10.0.0.127" while 10.0.0.128/25 takes the block range: "10.0.0.128–10.0.0.255".**
2. Both subnets are in the same VPC. What exactly makes `lab4-public-subnet` public and `lab4-private-subnet` private? **subnet `lab4-public-subnet` is considered public once it routes traffic from 0.0.0.0/0 to an internet gateway. whereas `lab4-private-subnet` lacks a direct route to the internet gateway and is therefore private.**
3. Why is the NAT gateway placed in the **public** subnet and not in the private one? **The NAT gateway is placed in the public subnet so it can reach the internet gateway and send outbound traffic from the private subnet out to the internet.**
4. `lab4-ec2-02` has no public IP address. Can someone on the internet open a connection to it? Can it download updates? Explain both answers. **Since `lab4-ec2-02` has no public IP address, no one on the internet can open a connection to it, but it can download updates because it is an outbound request which is allowed by routing to the NAT gateway.**
5. You tested internet access with Systems Manager instead of SSH. Why did the instances need `LabInstanceProfile` for this? **`LabInstanceProfile` attaches an IAM role to the EC2 instance so that its SSM agent can authenticate with AWS Systems Manager, letting you access the instance through AWS shell.**

## Problems and how I solved them (optional)

When creating the NAT gateway, its defaults to **Regional** which shows a different UI, asking for the VPC instead of the subnet. Switching to **Zonal** gives the same UI as per the instruction.

## AI note (optional)

Gemini suggested the change from **Regional** to **Zonal**. I confirmed it shows the same UI, asking for the subnet as per the instruction.

## Clean up

- [x] Instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] `lab4-vpc` deleted.
