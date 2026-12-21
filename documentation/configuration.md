# SafeLine Configuration

## Protected Application
- Application directory: `~/safeline-origin`
- Protected hostname: `safeline-lab.test`
- Application: Local Python HTTP test application
- Application listener: `0.0.0.0:8080`
- Kali network interface (`wlan0`): `192.168.0.102/24`

## SafeLine Proxy Configuration
- WAF proxy: SafeLine Tengine
- Tengine listener: `0.0.0.0:80`
- Tengine network mode: `host`
- Configured upstream: `192.168.0.102:8080`
- Upstream name: `backend_1`
- Management dashboard: `https://127.0.0.1:9443`
- Additional Tengine listener: `65443`

## Verified Traffic Flow

Legitimate requests to `http://safeline-lab.test` are forwarded by SafeLine Tengine to the Python test application at `192.168.0.102:8080`.

Malicious requests identified by SafeLine are blocked and return HTTP 403 responses. Corresponding security events are visible in the SafeLine dashboard.

The separate challenge verification route at `192.168.1.10:8080/challenge/v2/` is not the primary application upstream.

## Configuration Verification

The following commands were used to inspect the active deployment:

```bash
sudo docker inspect safeline-tengine --format 'Network mode: {{.HostConfig.NetworkMode}}'

sudo docker exec safeline-tengine nginx -T 2>&1 | grep -E 'listen |server_name|proxy_pass'

sudo ss -ltnp | grep ':8080'

```

The inspection confirmed the Tengine listener, protected hostname, upstream destination and Python application listener.

## Scope and Limitations

This configuration documents a local security testing environment. The tests demonstrate request filtering and blocking within the lab; they do not establish production-level security or comprehensive coverage of all attack techniques.
