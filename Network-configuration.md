The terraform configuration creates: 
* one (1) virtual private cloud
* Two (2) subnets
* One (1) route table which is associated with the two subnets
* One (1) internet gateway which serves as the route for the route table
* Four (4) security groups, one for RDS, one for ES, one for EFS, and one for the load balancer:
     
    1. RDS is made to be only privately accessible, but its security group allows traffic from the ECS security group on port 3306.

    2. The ECS security group has ingress for load balancer security group on both http and https, egress on port 3306 (so that it can communicate with RDS), egress on port 2049 (in order to communicate with EFS on NFS) and egress on port 443 (so that it can pull the container image "wordpress:php8.3-apache" from docker hub). 

    3. The EFS security group has ingress on port 2049 for the ECS security group.

    4. The load balancer security group has ingress both port 80 and 443 (http and https).
* One (1) load balancer.
* One (1) target group, with target type being "ip" and health check path of "/wp-admin/install.php".
* Two (1) listeners for the load balancer, one for http and the other for https
* One (1) dns record on route 53 to map registered domain name to load balancer dns. The "allow overwrite is set to true, hence it will overwrite a record with same name in route 53.
* One (1) efs file system
* One (1) efs access point for the efs file system
* Two (2) mount targets in each of the two subnets, whiles making use of the efs security group 
* One (1) volume for the container, using the efs file system


_Note that the wordpress container needs a database. The details of the RDS database (database host, database name, database username, and database password) are passed on to the wordpress container as environmental variables in the ECS task definition configuration._
* One (1) ecs cluster, within which the ecs task definition will run
* One (1) ecs task definition that will be run by an ecs service.
* One (1) ecs service, which specifies the vpc, subnets, security group for ecs, load balancer and target groups to run the container specified in the task definition. The target group is of type "ip", hence the ecs service dynamically registers the private ip of the container on the target group anytime you run the terraform configuration. 
 




