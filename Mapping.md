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

# Json to state

See `utils/json.ts` under `jsonldToState` for the full implementation details.


A json config file consists of two types, a graph based and an implicit based. The graph based defines it mediators separately whereas the implicit based defines its mediators implicitly in the actors themselves. To generalize the implicit based one we define `handleActor` where we check for implicitly defined mediators and use this function in both cases. Since an IRI can be different depending on the context, we generalize by using the full IRI for each parameter by utilizing a jsonld parser and expanding the terms.

# State to json

See `utils/json.ts` under `stateToJsonld` for the full implementation details.


The mapping to json is pretty straightforward and just the inverse of the json to state. However since we don't know the desired type, we will always export as a graph based type. This makes it also easier to create the config file since the location of both mediators and actors are fixed. For the parameters we compact the IRI by utilizing the same jsonld parser and compact the IRI. The way different parameters are defined is also explicitly taken care off here by checking the range of each parameter. 

