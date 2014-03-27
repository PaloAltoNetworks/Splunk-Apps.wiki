### Version Support ###

Splunk 6.x -- Palo Alto Networks App 4.x  
Splunk 5.x -- Palo Alto Networks App 3.x

### Source types ###

As Splunk indexes your Palo Alto Networks firewall data, the app will rename the sourcetypes to pan_threat, pan_traffic, pan_config, and pan_system depending on the logging facility. 

Log can be further filtered by type during search by using predefined macros.  The following macros are available in the search bar to filter on logs of a specific type.

- pan_traffic
- pan_threat
- pan_url
- pan_file
- pan_data
- pan_wildfire
- pan_wildfire_report
- pan_config
- pan_system

Use these macros in the search bar by surrounding them with back-ticks.

### WildFire Cloud Integration ###

WildFire analysis reports can be retrieved dynamically from the WildFire cloud after each analysis.  This retrieval requires a WildFire API Key from https://wildfire.paloaltonetworks.com

Malware analysis reports from the WildFire Cloud are dynamically downloaded and indexed when a WildFire log is received from a firewall.

### NetFlow ###

NetFlow graphs and charts are based on NetFlow data produced by Palo Alto Networks devices and converted to syslog messages by 3rd party software - NetFlow Integrator. Download a 30-day free trial of NetFlow Integrator at https://www.netflowlogic.com/downloads

Steps to configure:

- Install NetFlow Integrator on a separate server or together with Splunk Forwarder
- Point Palo Alto Networks device NetFlow settings to NetFlow Integrator server, default port 9995 with PAN-OS Field Types enabled (see [Administrator's Guide](https://live.paloaltonetworks.com/community/documentation/content?filterID=contentstatus[published]~category[administrators-guide]&filterID=contentstatus[published]~objecttype~objecttype[document]&itemView=detail))
- Enable NetFlow in the Splunk for Palo Alto Networks app setup page
- Restart Splunk for the previous change to take effect
- Add NetFlow Integrator output pointing to Splunk UDP port 10514
- Create Splunk UDP data input `sourcetype=flowintegrator`, which receives syslog messages on UDP port 10514, and `index=flowintegrator`.
- Enable NetFlow Integrator Palo Alto Networks Rules (10030 through 10035) and Converter (20093)

If you have any questions, or require any assistance with configuration please contact NetFlow Logic at https://netflowlogic.zendesk.com/home

### High Performance Value Store (HPVS) ###

The app uses the HPVS feature introduced in Splunk 5.0 and 6.0. This feature provides a tremendous performance improvement for dashboards and views. The views and dashboards make use of saved searches that store data on your search head. This means that disk storage on your search head will be consumed as a result of these searches. If you turn off these saved searches, your dashboards will not render. Or dashboard rendering will be really, really slow. Please post a question to answers.splunk.com if you'd like to explore alternatives. 

### Lookups ###

Lookups are provided for the threat_id and app field to provide additional information about threats and applications on the network.

### Using the form fields on the dashboards ###

All the dashboards work without any filtering values for the form fields. If you want to filter based on a field you should use asterisks before and after the search terms unless you are absolutely sure of the filter value.

Keep in mind that searches that have longer time ranges may take a little longer to return the results. 

### Modifying dashboards ###

Dashboards are built with SimpleXML, so they can be modified using the Splunk GUI.  To do this, click the __Edit__ menu in the top right of the dashboard and select __Edit Panels__.  You can drag panels to new positions, change the visualization (pie, column, area, etc), and modify the searches.  If you modify a dashboard and want to recover the original dashboard, delete the modified dashboard file in `$SPLUNK_HOME/etc/apps/SplunkforPaloAltoNetworks/local/data/ui/views` and restart Splunk.
