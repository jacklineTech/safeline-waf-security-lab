# SafeLine Configuration

## Protected Application
- Application directory: ~/safeline-origin
- Hostname: safeline-lab.test
- Application port: 8080
- Management port: 9443
- Tengine listener observed: 65443
- Tengine network mode: host

## Verification
The following commands were used to inspect the deployment:

sudo docker inspect safeline-tengine --format 'Network mode: {{.HostConfig.NetworkMode}}'

sudo docker exec safeline-tengine nginx -T 2>&1 | grep -E 'listen |server_name|proxy_pass'

## Items for Further Verification
- Active protection rules.
- Hostname-to-protection mapping.
- Confirmed upstream destination.
- Enabled detection and blocking policies.

These settings must be verified against the active configuration.
