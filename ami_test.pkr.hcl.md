# 1. Edit the file with credentials

Update the variables to use the access key, secret key, subnet ID, and security group.

# 2. Build the image

You cannot run validate on an HCL file. Instead, you just run `packer build .`

# 3. Verify image was successfully built

To confirm it was successfully created, log in to the AWS console using the credentials provided on the lab page, and then navigate to EC2 > AMIs. You should see it listed there.