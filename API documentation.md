# Introduction

TeamVault features a complete REST API using JSON. Authentication is using the normal usernames and passwords used for logging into the web application.

# API calls

## Secrets

"Secret" is an umbrella term for describing passwords, files and credit card information stored in TeamVault.

### Create a new Secret

`curl -H "Content-Type: application/json" -X POST --data "@secret_create.json" -u user:pass https:/example.com/api/secrets/`

**secret_create.json**:
```json
{
	"access_policy": "request",
	"allowed_groups": [
		"group1",
		"group2"
	],
	"allowed_users": [
		"trehn"
	],
	"description": "This is a description.",
	"name": "My new secret",
	"needs_changing_on_leave": true,
	"password": "s3cR1t!!1",
	"url": "https://secret.example.com/",
	"username": "jdoe"
}
```

**Reponse** (HTTP 201):

```json
{
	"access_policy": "request",
	"allowed_groups": [
		"group1",
		"group2"
	],
	"allowed_users": [
		"trehn"
	],
	"api_url": "https://example.com/api/secrets/18/",
	"created": "2014-12-16T14:28:37.630066Z",
	"created_by": "trehn",
	"current_revision": "https://example.com/api/secret-revisions/15/",
	"data_readable": true,
	"data_url": "https://example.com/api/secret-revisions/15/data",
	"description": "This is a description.",
	"last_read": "2014-12-16T14:28:38.820116Z",
	"name": "My new secret",
	"needs_changing_on_leave": true,
	"status": "ok",
	"url": "https://secret.example.com/",
	"username": "jdoe"
}
```
