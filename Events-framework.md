Each scriptable resource (A room, a type) has a field `eventArguments` with user-supplied arguments. Arguments may be an empty object (non-parametrized event). The absence of a key with arguments means the absence of an event itself.

```ts
interface IScriptable extends IAsset {
    /**
     * A map of maps of unknown values.
     * The first map lists all events, the second one lists names of arguments in one event.
     */
    eventArguments: {
        [key: string]: {
            [key: string]: unknown
        }
    },
    eventArgumentsID: number
}
```

Each scriptable resource also has a field `eventArgumentsID` that serves as a counter for naming new parametrized events.

Parametrized events may be created in any quantity. Arguments serve to tweak the behavior of triggers, usually to further filter the event:

* Collisions with a specific collision group;
* Listening to a specific message channel from WebSockets;
* Listening to a named Action.
* etc.

The list and type of arguments is supplied by a declaration file provided by a module.

If an event is not parametrized, then only one instance of this event may exist in one scriptable resource.

Each event is encoded as `${moduleName}.${eventCode}` for regular events and `${moduleName}.${eventCode}-${ID}` for parametrized.  
Each event has a file `${event}.js`, where `event` is the encoded name of a particular event (from the previous sentence).
`core` is the reserved module name for built-in events.

Before the new events system is implemented, the only events are:

* `core.create`
* `core.step`
* `core.draw`
* `core.destroy`

They are added to every new type.

When the new events system is implemented, these four events are still present but are not added automatically.

# Declaration files for module-provided and built-in events

TODO when the file-based system is fully implemented.