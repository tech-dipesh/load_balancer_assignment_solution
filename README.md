# Load Balancing Assignment with Local Proxy Server & Docker:

## Achieved:
- Two servers with different content using Docker containers with nginx
- Load balancer routing with HAProxy using round-robin method
- Automatic failover on server failure
## Run The System:
git clone https://github.com/tech-dipesh/load_balancer_assignment_solution.git
cd load_balancer_solution
docker compose up -d (Needs to Docker Setup on the Local System)
> **Note:** Docker needs to be installed and running on your local system
## Test the System:
`curl http://localhost:8080`
`curl http://localhost:8080`
### Run With Reliable Test:
``` bash
 for i in {1..100}; do curl http://localhost:8080; done
```
## Result:
<h1>Server 1</h1>
<h1>Server 2 </h2>

## Key Feature:
> Even if there's a server failure, there is always a backup of another server. The load balancer automatically routes traffic to healthy servers only.