# keycloak-demo

## Keycloack sources
https://github.com/keycloak/keycloak

## Docker install
https://hub.docker.com/r/jboss/keycloak/  
`docker run -e KEYCLOAK_USER=<USERNAME> -e KEYCLOAK_PASSWORD=<PASSWORD> -p 8080:8080 jboss/keycloak`

## Use your personnal google/gmail SMTP
![](https://github.com/adrmille/keycloak-demo/blob/master/wiki/img/keycloak-email-config.PNG)

### Google password - I'm smart I use Two Factor Authentication (2FA) ?
1. go to https://myaccount.google.com/apppasswords
2. generate a new unique password for your keycloack application  
```diff
- Be aware that this password can bypass 2FA, so don't lose it ! 
- Delete it as soon as possible, once your demo is finished
```

## 