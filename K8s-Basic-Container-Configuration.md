## Container port

```
...
spec:
  containers:
     - name: <metadata-name>
     - image: <image-name>
     ports:
     - containerPort: 80
...
```

## Config Map
The <metadata-name> is important as other containers will use this as a reference
```
apiVersion: v1
metadata:
  name: <metadata-name>
data:
   myKey: myValue
   anoterKey: anotherValue
   <key>: <value>
...
```

Then from the referencing container:

```
...
spec:
  containers:
     - name: <metadata-name>
     - image: <image-name>
     env:
     - name: MY_VAR
     valueFrom:
        configMapKeyRef:
           name: <mapconfig-metadata-name>
           key: <key>
```