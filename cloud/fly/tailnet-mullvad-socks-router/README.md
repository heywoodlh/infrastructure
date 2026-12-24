```
fly launch --no-deploy --copy-config
./populate-secrets.sh
fly deploy
```

On the prompt to tweak settings, press "yes", set port to 0.

Clients use Mullvad's SOCKS5 server at `10.64.0.1:1080`, which this machine
reaches through its WireGuard tunnel and advertises to the tailnet as the
subnet route `10.64.0.1/32`:

```
curl --proxy socks5://10.64.0.1:1080 ipinfo.io/ip
```

`10.64.0.1:1080` is a routed destination, so the tailnet policy has to grant
the routed address, not just the router's own tailnet address: the Socks grant
in `heywoodlh/tailscale-acl` carries `10.64.0.1/32:1080` beside
`tag:socks:1080`. Without it tailscaled drops the traffic with
`Drop: TCP{<client> > 10.64.0.1:1080} ... no rules matched`.

Only one node may advertise `10.64.0.1/32`. A second advertiser (such as an
on-prem Mullvad tunnel) takes over the route for some clients, and when its
tunnel goes stale the proxy looks down even though this machine is healthy.

Verify from the machine itself:

```
fly ssh console -a tailnet-mullvad-socks-router
tailscale debug prefs | grep -A2 AdvertiseRoutes
nc -zv 10.64.0.1 1080
```
