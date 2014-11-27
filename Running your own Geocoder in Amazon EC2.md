## This guide will explain how to run your own high volume geocoder inside Amazon EC2 cloud in less than 5 minutes.

***


### Overview
We have put together a complete installed server that includes TIGER Database plus the Geocoder and also a REST JSON API node.js app that wraps all that functionality to offer you a simple boxed solution to start geocoding as if you were hitting Google Maps API. This is available as AMI ([Amazon Machine Image](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)) and you can fire up an EC2 ([Amazon's Server Cloud](http://aws.amazon.com/ec2/)) using this image and simply be up and going with your Geocoding API.

The following is currently installed on the AMI:
- Ubuntu 14.04.1 LTS (Trusty)
- Postgres 9.3
- Postgis 2.1
- TIGER 2013 database
- Redis 2.6
- NodeJs 10.32

All this comes free of charge as they are Open Source software. You should consult each of these maintainers' licensing terms to ensure they do not conflict with your own policies.

### AMI Instance Sizing
TIGER Database is about 100GiB in size and includes all US states. Geocoding is 100% a Postgres task, hence the Database will take most of the load on this. As you can imagine, if you geocode across the US, ideally you will have the full 100GiB loaded into the RAM. The response times vary greatly depending on whether or not the requested data is already into RAM or it needs to be brought in. If it needs to be brought in, the HDD latency will greatly affect the response time.

In short, we have sized up the TIGER geocoder installation against 1x 30GiB SSD for the os and 4x 30GiB SSDs (placed them in RAID 0 to maximize the SSD read throughput) for the postgres database. The SSDs are available from [Amazon EBS](http://aws.amazon.com/ebs/).

When choosing an [EC2 Instance Type](http://aws.amazon.com/ec2/pricing/), the focus should be on RAM rather than number of vCPUs or disk storage. We recommend the Memory Optimized instance types in the R3.xx family. 
* r3.large should be minimum recommended
* r3.xlarge is our ideal target

You can definitely install on less powerful instance types such as t2.medium but, the RPS (request per second) throughput will be greatly reduced. Geocoding Intersections is particularly heavy due to the nature of the operation that reads all matches for 2 streets and attempts to see if their GeoShape intersects. This can yield as much as several thousand matches that need intersected and tested.

### Adjusting Postgres parameters
Based on the EC2 instance size you choose, you need to make few adjustments to tell Postgres how much memory you've allocated. More is always better when dealing with geocoding, however, based on our various load tests, we determined that 15GB of RAM is a decent minimum with 30GB of RAM being ideal for high volume daily jobs.

Once you connect to your instance as superuser, edit:
/etc/postgresql/9.3/main/postgresql.conf 



### Dealing with disasters
The good news is that the TIGER Geocoder AMI is a read only server (except redis caching). It does not need to write data on the Postgres database hence, in case your machine is lost, you simply can launch a new AMI and get going in few minutes. The only recoverable loss is the already geocoded addresses that were stored in Redis server cache, but that cache is being rebuilt as you resume geocoding again.

### Troubleshooting