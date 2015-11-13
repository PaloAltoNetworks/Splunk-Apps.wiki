  
### This page has been deprecated.  Please refer to the new documentation site at http://pansplunk.readthedocs.org/en/latest/commands.html ###



There are 3 custom commands in the app that can call back to the Palo Alto Networks next-generation firewall to make changes.  These commands take the events from the search as input, and make changes to the firewall according to how you use them.

### Share user login information

**Command: `panupdate`**

The Palo Alto Networks firewall will inform Splunk of the user generating each connection via the syslogs it sends to Splunk.  This assumes that the firewall is getting the login information from AD or some other authentication system, to know what user is logged into the device generating the traffic.

If authentication logs are being indexed by Splunk, then Splunk can share knowledge of where users are logged in to the firewall.  For example, if Splunk is receiving a radius authentication log where 'user' is the field containing the user who authenticated, and 'ip' is the field containing the IP address where the user logged in, then you can map the user to the ip on the firewall using the `panupdate` command like so:

`index=main sourcetype=radius | rename user AS addruser | rename ip AS addrip | panupdate device="192.168.4.211"`

This would cause the firewall with management IP 192.168.4.211 to receive the user-to-IP mapping.  The mapping times out after 30 minutes.

### Tag an IP address for a Dynamic Address Group

**Command: `pantag`**

Added in App version 4.1

Tagging an IP address means setting metadata on the firewall for that IP, which causes it to be added to corresponding Dynamic Address Groups in the firewall security policy.  For example, you could create a rule in the security policy that blocks and IP address with the tag 'bad-actor'.  Initially, no IP addresses would be blocked, but you can create a search in Splunk for criteria that represents a problem device, and trigger a tagging of that IP address with the 'bad-actor' tag.  The firewall would add the IP address to the Dynamic Address Group in the policy automatically and begin blocking the IP.

Blocking a bad actor is just the beginning, and you aren't limited to allow or deny as your options.  You could tag an IP address for additional scrutiny by the Threat Prevention engine, or as a known trusted server to be given additional permissions.  The behaviors are defined by your security policy, and how you treat IP addresses with specific tags.

You can tag an IP address using the `pantag` command like so:

`index=pan_logs sourcetype=pan_wildfire category=malicious | pantag device="1.0.0.1" action="add" field="dst_ip" tag="malware-infected"`

In this example, any device that downloads a malicious file as determined by [WildFire](https://www.paloaltonetworks.com/products/technologies/wildfire.html) will be tagged with `malware-downloaded`.  Your security policy could limit the reach of IP addresses with this tag until the incident is remediated.

Note:  IP is tagged on the firewall immediately, however, it can take up to 60 seconds for the tagged IP addresses to show up in the corresponding Dynamic Address Group in the security policy.  This delay is intentional to prevent accidental DoS scenarios.

### Modify address group objects

**Command: `panblock`**

Modify the configuration of the firewall address groups to include IP addresses from events in Splunk.  This is similar to tagging IP addresses and works the same way, but is much less dynamic than tagging because it is modifying the firewall configuration and requires a configuration commit.

`index=pan_logs sourcetype=pan_threat log_subtype=vulnerability | stats dc(src_ip) by (src_ip) | panblock device="1.0.0.1" action="add" group="attackers"`