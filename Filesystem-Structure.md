# [`/`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections)

When connected to Zabbix API, filesystem will mimic frontend design.
This way the layout will be familiar to anyone who saw Zabbix web interface.

When representing exported files, filesystem will represent only a subtree (e.g. `/configuration/templates`).
But the layout will be otherwise the same to ensure compatibility of these use cases.

## [`/monitoring`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring)

### [`/monitoring/dashboard`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/dashboard)

### [`/monitoring/problems`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/problems)

### [`/monitoring/hosts`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/hosts)

### [`/monitoring/overview`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/overview)

### [`/monitoring/latest_data`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/latest_data)

### [`/monitoring/maps`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/maps)

### [`/monitoring/discovery`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/discovery)

### [`/monitoring/services`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/monitoring/it_services)

## [`/inventory`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/inventory)

### [`/inventory/overview`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/inventory/overview)

### [`/inventory/hosts`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/inventory/hosts)

## [`/reports`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports)

### [`/reports/system_information`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/status_of_zabbix)

### [`/reports/scheduled_reports`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/scheduled)

### [`/reports/availability_report`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/availability)

### [`/reports/triggers_top_100`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/triggers_top)

### [`/reports/audit`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/audit)

### [`/reports/action_log`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/action_log)

### [`/reports/notifications`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/reports/notifications)

## [`/configuration`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration)

### [`/configuration/host_groups`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hostgroups)

#### `/configuration/host_groups/<host group name>`

This is a directory listing all members of a specific host group.
Number of templates and hosts can be easily obtained using `find -lname '/templates/*'` and `find -lname '/hosts/*'` respectively.

##### `/configuration/host_groups/<host group name>/<template or host name>`

This is a symbolic link either to `/configuration/templates/<template name>` or `/configuration/hosts/<host name>`.

### [`/configuration/templates`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates)

#### [`/configuration/templates/items`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates/items)

#### [`/configuration/templates/triggers`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates/triggers)

#### [`/configuration/templates/graphs`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates/graphs)

#### [`/configuration/templates/discovery_rules`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates/discovery)

#### [`/configuration/templates/web_scenarios`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/templates/web)

### [`/configuration/hosts`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts)

#### [`/configuration/hosts/items`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts/items)

#### [`/configuration/hosts/triggers`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts/triggers)

#### [`/configuration/hosts/graphs`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts/graphs)

#### [`/configuration/hosts/discovery_rules`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts/discovery)

#### [`/configuration/hosts/web_scenarios`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/hosts/web)

### [`/configuration/maintenance`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/maintenance)

### [`/configuration/actions`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/actions)

### [`/configuration/event_correlation`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/correlation)

### [`/configuration/discovery`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/discovery)

### [`/configuration/services`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/configuration/itservices)

## [`/administration`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration)

### [`/administration/general`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/general)

### [`/administration/proxies`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/proxies)

### [`/administration/authentication`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/authentication)

### [`/administration/user_groups`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/user_groups)

### [`/administration/user_roles`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/user_roles)

### [`/administration/users`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/users)

### [`/administration/media_types`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/mediatypes)

### [`/administration/scripts`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/scripts)

### [`/administration/queue`](https://www.zabbix.com/documentation/current/manual/web_interface/frontend_sections/administration/queue)
