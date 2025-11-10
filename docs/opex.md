# Demonstrate the Operations Experience

## Installing the Chef Client on your node(s)

> PUT THE DOWNLOAD PATH HERE

## Bootstrap

Add the following to the client.rb file. This will be in `/etc/chef/` or `C:\Chef`

```text
chef_server_url 'https://pgatourhq.saas.chef.io/organizations/demo'
validation_key 'C:\chef\demo-validator.pem'
ssl_verify_mode :verify_none
chef_license 'accept'
node_name '$node_name'
```

> Replace $node_name with the name of the server as you would like it represented in the Chef database as the primary name. This can be short name or FQDN.

---
[Return to README.md](README.md)

