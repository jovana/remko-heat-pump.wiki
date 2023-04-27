Below are two examples of controlling your interface using Home Assistant.

## Setup rest_command
1. Create a new file named ``` remko_heatpump_commands.yaml ``` into the folder /config/rest_command.

2. Past the below code into the newly created file:

```
remko_set_domestic_hot_water:
  url: http://<IP_ADDRESS>/cgi-bin/webapi.cgi
  method: POST
  headers:
    accept: "application/json, text/html"
  payload: '{"SMT_ID":"0000000000000000", "query_list":[1079], "values": {"1079": "{{status}}" }}'
  content_type:  'application/json; charset=utf-8'
  # verify_ssl: true

remko_set_heating_status:
  url: http://<IP_ADDRESS>/cgi-bin/webapi.cgi
  method: POST
  headers:
    accept: "application/json, text/html"
  payload: '{"SMT_ID":"0000000000000000", "query_list":[1088], "values": {"1088": "{{status}}" }}'
  content_type:  'application/json; charset=utf-8'
  # verify_ssl: true

```

3. Add the below code to the ``` configuration.yaml ``` file (only if this line does not exist already)
```
rest_command: !include_dir_merge_named rest_command/
``` 


