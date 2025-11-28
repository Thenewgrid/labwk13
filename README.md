# terraform-s3-backend-lab

### When is the state file created?

- After terrafrom apply is ran.

### When is the lock file present?

- When terrafrom init is ran.

### Is the lock file always in the bucket after it is created?

- No the lock file is deleted after terraform apply is ran.


## Screenshot 1 (state file)

![image1](lab13_sc1.png "image1")

## Screenshot 2 (lock file and the state file)

![image2](lab13_sc2.png "image2")