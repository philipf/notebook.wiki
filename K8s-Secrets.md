YAML file with `kind: Secret` also note `stringData` section

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: <secret-name>
stringData:
  <key1>: <value1>
  <key2>: <value2>
```

```bash
kubectl apply -f <secret.yaml>
```

Then to use in `Pod` as an environment variable

```yaml
...
spec:
  ...
  env:
    - name: MY_PASSWORD
    valueFrom:
      secretKeyRef: <secret-name>
      key: <key1>
...
```