[Home](.) > [Deployments And Infrastructure](Deployments-and-Infrastructure) > **Tag Based Deployments**
***


## Tag Based Deployments:


Deployments and builds are initiated via GitHub actions.

We have four environments: tools, dev, test, and prod - with an associated
GitHub Actions YAML file for each.

Deployments should be done on the lower envs prior to deployment to prod.


### Command Reference:

Build backend:

```bash
make build-backend
```

Terraform:

```bash
make plan
```
```bash
make apply
```

Tagging and Deployment:
```
make tag-<env-name>
```

