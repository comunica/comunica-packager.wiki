# The state

### Parameters
 
The parameters for each object (mediator/actor) is an object where the keys are the full IRI of each parameter and the value is an object representing the entire parameter with information about its range, whether it is required etc. It also has a property `value` representing the actual value of the given parameter. When not found it means this parameter is not used.

```
{
    ...
    https://linkedsoftwaredependencies.org/bundles/npm/@comunica/mediator-number/Mediator/Number/field: {
        range:"xsd:string",
        required:true,
        unique:true
        value: "time"
    },
    ...
}
```

### Actors and Mediators

The actors are grouped by their bus type. They are stored in an object where the keys are bus types and the values are arrays of actors. An actor is then defined as an object with information about its type, id and parameters. Mediators are defined in the same manner except that these are not grouped by bus type but just stored in one array.

```
{
    @id: "Http#ActorHttpNodeFetch",
    actorName: "ActorHttpNodeFetch",
    parameters: Object
}
```

