Results of 3 common actions:

`get` actions looks for an object on the given path.
```bash
/users/userA
```

`set` actions updates an object on the given path passing another object.
```bash
/users/userA

{
    name: "Mark",
    age 30
}
```
`query` actions looks for an object on the given path for the conditions passed:
```bash
/users/*

{
    name: "Mark"
}
```
It will return all users named "Mark".

## Environtment
<img width="25%" vspace="20" src="https://github.com/rotorlab/server-node/raw/master/images/MacBookPro_.png">

- Database size: ~15 MB

|Times | x 10 | x 100 | x 1000 | x 10000 |
|---|---|---|---|---|
| GET  | 49 ms. | 0.1 s. | 1.5 s. | 17.6 s.
| QUERY  | 18 ms. | 0.1 s. | 1.9 s. | 37.5 s.
| POST  | 731 ms. | 3.4 s. | 33.5 s. | 285.5 s.