# Using FACT with Authentication

## Overview

1. Concept
2. Configuration
3. Default Privileges

## Concept

By utilizing [flask_security](https://pythonhosted.org/Flask-Security/), a role based access control was added as an optional feature to secure the FACT GUI. The idea is to define a privilege to each functionality and link that privilege to a set of roles. E.g. let upload analysis and update analysis have the privilege __submit__. Then the endpoints `/upload`, `/rest/firmware` and all secondary paths require the __submit__ privilege.
To ease the amount of configuration, this privilege can be applied to multiple roles as well as one or none role.

The standard browser interface is given an additional login/logout tab to enter username/password. Additionally an api key is generated for each user which can be used in the _Authorization_ header field of a http request to authenticate against the REST-API.

## Configuration

The authentication feature is turned off by default to keep backwards compatibility as well as spare internal setups the unnecessary overhead.
Turning it on is achieved by simply setting the `authentication` option in the config file to `true`.
The authentication feature comes packaged with a user management tool `src/manage_users.py` that can create users and roles. Also it allows adding/removing roles to/from users and listing the api key for an existing user.
A GUI based user management is not considered yet.

Adding privileges to a role can be achieved by changing the `PRIVILEGES` field in the `src/security_switch.py` script.
This field is a dictionary mapping each privilege to a set of roles.
The privilege of an endpoint is given to the `roles_accepted` decorator of the endpoint function. Thus, by changing the parameter of the endpoint, the privilege can be changed.
