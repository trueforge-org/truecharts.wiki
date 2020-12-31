
### Image

- Application Name

- Image Repository

- Image Tag

- Image Pull Policy

- Update Strategy

- Restart Policy

### Container settings

- Extra Env

### Networking

- Host Network (checkbox)
  
- UI on Ingress (checkbox)
  - Hostname (string)
  - Use selfsigned certificate (checkbox)
    (if false:)
	- Use default wildcard certificate (checkbox)
	- Use existing certificate (string)
   - Url for Forward Authentication (string)


### App Specific Settings

- Log level (string

- email (String/email) (can we sanitise this?)
- provider (dropdown?) (String)
  - project (String)
  - apikey (string
- wildcardDomain (string, optional)

Enable/Disable Ingress Entrypoints:
- UI (9000 TCP) 
- Web (80/443)
- DNS (53 TCP, 53 UDP)

### Storage:

(Delete those that aren't needed on case-by-case basis)

- Config Hostpath Enabled

# Future Additions

- Add extra args
- Add replica count when supported (multinode/HA)
