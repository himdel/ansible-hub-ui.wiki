### Collections

can be uploaded through My Namespaces > detail > Upload Collection,
once a namespace of the appropriate name exists (`namespace-collection-version.tar.gz`)

### Namespaces / My Namespaces

can be created manually - My Namespaces > Create

### Users / Groups

can be created manually

### Approval

TODO

### Container Registry

```
docker login localhost:5001
for foo in  postgres mongo redis node  ; do
  docker pull $foo
  docker image tag $foo localhost:5001/$foo:latest
  docker push localhost:5001/$foo:latest
done
```

### Remote remotes

follow https://console.redhat.com/ansible/automation-hub/token to configure sync