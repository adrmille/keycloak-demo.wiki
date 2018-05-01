# Keycloak demo

## Keycloack sources
https://github.com/keycloak/keycloak

## Docker install
https://hub.docker.com/r/jboss/keycloak/  
`docker run --name keycloack -e KEYCLOAK_USER=<USERNAME> -e KEYCLOAK_PASSWORD=<PASSWORD> -p 8080:8080 jboss/keycloak`

## Use your personnal google/gmail SMTP
![](https://github.com/adrmille/keycloak-demo/blob/master/wiki/img/keycloak-email-config.PNG)

### Google password - I'm smart I use Two Factor Authentication (2FA) ?
1. go to https://myaccount.google.com/apppasswords
2. generate a new unique password for your keycloack application  
```diff
- Be aware that this password can bypass 2FA, so don't lose it ! 
- Delete it as soon as possible, once your demo is finished
```

## Active Identity Providers - Google

### In Keycloack create the identity providers
![](https://github.com/adrmille/keycloak-demo/blob/master/wiki/img/identity-providers-1.png)

Also copy somewhere the "Redirect URI"
![](https://github.com/adrmille/keycloak-demo/blob/master/wiki/img/identity-providers-google-conf.png)

### On Google side
It's well explained here by Martin O'Connor
https://github.com/metadatacenter/cedar-docs/wiki/Configuring-Keycloak-to-use-Google-Identity-Provider

1. Move to Google APIs Portal: https://console.developers.google.com and define a new API.
2. Click on the Create Credentials button and choose OAuth Client ID
3. In the following window, select Web application as Application type
4. In the Authorized Redirect URI: you have to specify your Keycloak URI, relative to your Realm (see previous chapter)  
in our case https://localhost:8080/auth/realms/master/broker/google/endpoint  
6. Update Keycloack "Identity Providers" with the ClientID and Secret (see previous chapter)
7. Go to: https://console.developers.google.com/
8. Search for "Google+ API" application
9. Click "Enable"


