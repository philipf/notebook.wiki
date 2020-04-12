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
```
...
metadata:
  name: <container-name>
data:
   myKey: myValue
   anoterKey: anotherValue
   <key>: <value>
...
```