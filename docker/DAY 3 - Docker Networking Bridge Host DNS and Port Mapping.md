# DAY 3 — Docker Networking: Bridge, Host, DNS and Port Mapping

## Network modes
- **Bridge:** common standalone default; user-defined bridges provide name-based DNS between attached containers.
- **Host:** shares host network namespace on supported Linux; port publishing differs.
- **None:** no normal external networking.
- **Overlay:** connects services across hosts in Swarm.

Prefer user-defined bridges for application stacks.

## Create user-defined bridge
~~~bash
docker network create app-net
docker run -d --name api --network app-net nginx:stable
docker run --rm --network app-net busybox:stable nslookup api
docker run --rm --network app-net busybox:stable wget -qO- http://api
docker network inspect app-net
~~~
Name resolution is scoped to that Docker network, not public DNS.

## Port publishing
~~~bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx:stable
curl -I http://127.0.0.1:8080
docker port web
~~~
Format: host address:host port:container port. Binding to 127.0.0.1 limits host loopback access. Publishing without host IP commonly binds all interfaces. EXPOSE is metadata; it does not publish a port.

## Packet path
Resolve name → route to host → host firewall/Docker rules → forward host port to container port → app listener → response. Peers on same user-defined bridge use container name and container port; host publishing is not required between peers.

## Diagnostics
~~~bash
ip addr
ip route
ss -lntp
ping -c 3 127.0.0.1
traceroute 1.1.1.1
dig api
nslookup api
docker ps
docker port web
docker network ls
docker network inspect app-net
docker inspect web
docker logs web
~~~
Use ping for ICMP reachability, traceroute to inspect the path, and dig/nslookup to test DNS. Use ss to confirm listeners and ip route to inspect routing. Inside containers use getent hosts, nslookup, curl or wget if installed. Minimal images may lack ping/traceroute/dig; ICMP failure alone does not prove TCP is broken.

## Deliberate failure
Map host port to the wrong container port. Use curl -v, docker port, inspect and logs to distinguish missing mapping, wrong container port and application listener. Restore mapping. Attach client to a different network and observe DNS scope.

## Troubleshooting
Name fails → resolver/network membership/name. Refused → no listener or wrong port. Timeout → route/firewall/security/drop/app hang. Host works but peer fails → network membership/DNS/listener. Unexpected exposure → host binding and firewall.

## Production
Use explicit networks, expose only required ports, bind admin endpoints privately, separate tiers and monitor firewall/Docker rules. Distinguish Docker networking from VPC routes/security groups.

## Interview mental model
**Resolve name, route, verify listener, then inspect forwarding and firewall. Host and container ports are distinct endpoints.**