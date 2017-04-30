

### Features
- Checking TMac's in and out of the Dojo
- The guard at the gate clicks on a _confirm_ button
- Guards at the gate will have basic login (with name of the guard) - we'll need 1 mifi at the gate for internet backup


### Datastore structure

```
Ref: 
/macs/<id>/
  - /<timestamp>/
    - /<user>
    - /type: <checkin / checkout>
    - /confirm: <true/false>
    - /confirmer: <guard's name>

```