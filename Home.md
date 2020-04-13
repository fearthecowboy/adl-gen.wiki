Getting Started:

# Prerequisites:

- Node JS 12+  
- AutoRest -- `npm install -g autorest` 
- VSCode 

## Sample

Generate some ADL:

``` powershell
autorest --use:https://github.com/fearthecowboy/adl-gen/releases/download/0.1.0/autorest-adl-0.1.0.tgz https://github.com/azure/azure-rest-api-specs/tree/master/specification/compute/resource-manager/readme.md
```

Install the typings:

> `cd generated` <br>
> `npm install`

and then you can edit it in vscode

> code . 

 