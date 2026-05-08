List all active environments for a specific project in the dbt Cloud account.

This tool retrieves environments from the dbt Admin API. Environments represent the deployment targets for dbt projects (e.g., development, staging, production).

Parameters:
- **project_id**: The ID of the project to list environments for

Returns a list of environment objects with:
- **id**: The environment ID
- **name**: The environment name
- **type**: The environment type (e.g., "deployment" or "development")
- **deployment_type**: The deployment type (e.g., "production", "staging", or null for non-deployment environments)
- **credentials_id**: The credentials ID associated with the environment
- **dbt_version**: The dbt version configured for the environment

Use this tool to discover available environments for a project, identify production vs development environments, or find the correct environment ID for other operations.
