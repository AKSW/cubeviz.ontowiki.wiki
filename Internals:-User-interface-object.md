This object contains information about the whole user interface. Primary it is used for store data about the chart and its settings (from visualization selector). The user interface object will be stored on the server identified by its JSON serialization, because of that it should only contain simple data structures.

The following code illustrate 

```
// this.app._.ui
{
    visualization: {
        label: "",
        className: ""
    }

    settings: {

    }
}
```

### ui.visualization

