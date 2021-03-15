[guidelines](https://github.com/ansible/ansible-hub-ui/blob/master/developer_guidelines.md)
[project wiki](https://github.com/ansible/galaxy_ng/wiki/)
[Devel setup](https://github.com/ansible/galaxy_ng/wiki/Development-Setup)

### Install

### Rebuild after update

### Run

### Run integration tests

[tests readme](https://github.com/ansible/ansible-hub-ui/blob/master/test/README.md)

Create `ansible-hub-ui/test/cypress.env.json`:

```json
{
    "prefix": "/api/automation-hub",
    "username": "admin",
    "password": "admin"
}
```

Run

```sh
cd ansible-hub-ui/test
npm ci
npm run cypress:chrome # or cypress:chromium or cypress:firefox
```

### Run python console

### Cleanup

### Common errors
