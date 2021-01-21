# How to Create Secrets for a Service

1. Create Secrets
  * Create a secret engine via Vault UI
  * Create a secret inside the engine and fill it with keys and values

2. Create a policy associated with the service
  * Create a new policy via Vault UI
  * Edit policy and populate it with required capabilities

3. Create a role
  * Create a new role via console with attached policy 

```ps
$ vault write auth/approle/role/my-role \ 
    secret_id_ttl=10m \ 
    token_num_uses=10 \ 
    token_ttl=20m \ 
    token_max_ttl=30m \ 
    secret_id_num_uses=40 \ 
    policies="my-policy"
```

4. Get a role token
  * All requests must contains a higher level token to have access to the role management
  * Secret IDs have their TTL
  * Request the role ID 

```ps
$ curl \ 
    --header "X-Vault-Token: ..." \ 
    http://127.0.0.1:8200/v1/auth/approle/role/my-role/role-id
```

  * Request the secret ID 

```ps
$ curl \
    --header "X-Vault-Token: ..." \
    --request POST \
     http://127.0.0.1:8200/v1/auth/approle/role/my-role/secret-id
```

  * Log in to Vault with obtained role and secret IDs 

```ps
{
  "role_id": "59d6d1ca-47bb-4e7e-a40b-8be3bc5a0ba8",
  "secret_id": "84896a0c-1347-aa90-a4f6-aca8b7558780"
}

$ curl \
    --request POST \
    --data @payload.json \
    http://127.0.0.1:8200/v1/auth/approle/login
```

  * Obtain a role token from a login response

5. Get secrets

```ps
$ curl \
    --header "X-Vault-Token: ..." \
     http://127.0.0.1:8200/v1/my-secret-engine/data/my-secret
```