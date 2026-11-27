# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Ang Panha
- **Student ID:** e20221707
- **Learner Lab user name:** user5620100=ANG_PANHA
- **Date completed:** 26/11/2026

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)? nvme1n1

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy? **The bucket endpoint didn't have a policy so it rejects all access. The bucket policy allows it back.**


2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`? **It gets deleted alongside the root volume.**

3. Why did you run `mkfs` on `instance-1` but not on `instance-2`? **You only need to run it once to create a file system for the backup volume, not instance-1. When reattach the backup volume to instance-2, naturally that same file system should still be there, so you don't need to recreate it. If you tried, it will overwrite the old file system along with every files inside, essentially deleting the data.**

4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets? **An EFS is shared between the 2 instances via the NFS protocol, sharing data within the network. An EBS is just a block volume meant to be attached to one instance. Since an EFS only shares data from its volume to instances within the same network, only instances that have mount the EFS on a local directory in itself could they use the EFS block.**

5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers. **a: S3, b: EBS, c: EFS**

## Problems and how I solved them (optional)

| Problems | Solutions |
| -------- | --------- |
| Not enough storage when building from github | Increase volume space (8GB -> 16GB) |
| Couldn't tell if the EFS was mounted on ~/efsmount | `mountpoint -q efsmount && echo "MOUNTED" \|\| echo "NOT MOUNTED"` |

## AI note (optional)

- Referencing the one problem mentioned above, the error was vague, so Gemini took a look at it, and immediately pinpoint the issue on the storage capacity.
- For smaller verification checks (in case a step was skipped), Gemini suggested a few command lines to use such as: mountpoint -q efsmount && echo "MOUNTED" || echo "NOT MOUNTED"

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
