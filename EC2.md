# Linux & Windows on Amazon's EC2

`Lab went smoothly and I didn't have any issues`
***
1. Create an instance on EC2 and download the SSH key (KEEP THIS SAFE | NEED THIS TO SSH IN)
   Keep default settings - upgrading components could cost $$
   SSH in w: `ssh ec2-user@<IPADDR> -i <Directory to Key>`
2. Install python 3.8 w: `sudo yum install python38`
3. Start a simple Python http server on port 9000:
  * `mkdir test-firewall` (make directory)
  * `cd test-firewall` (Go to the directory)
  * `echo "Testing EC2 Firewall" > index.html` (Create new file index.html with phrase written)
 * `python3 -m http.server 9000` (Start server on port 9000)
4. Create a security group inbound rule for port 9000
 * Go to security and open groups -> edit inbound rules -> Add rule -> Custom TCP: 9000 + 0.0.0.0/0 (Anyone from the internet)
5. To make a Windows machine, repeat step 1 above but add 3389 (RDP) and make sure to use the existing SC group.
6. Get windows password: Dropdown actions -> Security -> Get Windows Password -> Browse to Key pair file and Decrypt Pass