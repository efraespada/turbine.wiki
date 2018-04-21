# Benchmark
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

|Times | x1000 |
|---|---|
| GET  | 1.583 s.
| QUERY  | 1.907 s.
| POST  | 33.521 s.
