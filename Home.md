Welcome to the actions-template wiki!

General guidance on how reusable workflows work.

* Inputs

Inputs are always called from <code>with:</code> map. Inputs are raw values (i.e. not encrypted non redacted values)

* Secrets

Secrets <code>secrets:</code> are always redacted values stored in the following levels

- Org: Available for the whole organization
- Repo: Available for the whole repository (Must be placed under Settings > Secrets > Actions)
- Environment: Available in a specific repo / environment. (Must be placed under Settings > Environment > <Environment name> > Add secret)

#TODO: add some examples 