A `VisType` defines the parameters, methods, schemas, and `Renderbot` a `Vis` object will use to render an elasticsearch response to the DOM. Since many of the different visualization types have common features, there are sub-classes of `VisType` which you will likely utilize:

 - `VislibVisType`: use the vislib for rendering, examples include [histogram](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/vislib/histogram.js) and [tilemap](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/vislib/tile_map.js)
 - `TemplateVisType`: use angular to render a template, examples include [markdown](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/markdown_vis/markdown_vis.js) and [table](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/table_vis/table_vis.js)

## the construct a visType

Check out this annotated sample visType:

```js
// to create a visType we don't subclass the VisType class as one
// might expect (so that `vis instanceof VisType`) we instantiate it
// so that `vis.type === vis2.type` and `vis.type instanceof VisType`
var simpleHistoVisType = new VislibVisType({

  // visTypes have a name, which in many ways is like it's ID.
  name: 'histogram',

  // visTypes define some values used for display
  title: 'Simple Histogram',
  icon: ...,
  description: ...,

  // the params: key defines what type of parameters this visualization accepts
  params: {

    // a template used by the visualization editor to modify these params
    editor: require('text!plugins/simple_histo/editor.html')

    // default values for the params
    defaults: {
      keepItSimple: true
    }
  },

  // a visType's schemas define the different capabilities aggConfigs can serve
  // for a visualization. They are used by kibana to understand the purpose of
  // an aggregation and by the visualize editor to aid in defining the vis
  schemas: new Schemas([
    {
      group: 'metrics',
      name: 'metric',
      title: 'Y-Axis',
      min: 1
    },
    {
      group: 'buckets',
      name: 'segment',
      title: 'X-Axis',
      min: 0,
      max: 1
    }
  ])
});
```

## register the visType?

The `simpleHistoVisType` can now be used to create `Vis` objects, but only by developers who know it exists. In order to make it available to the visualize editor and users of the visualize app we need to add it to the vis_types registry. In order to do this, wrap up the creation of the visType in a private module and pass it into the registry like so:

```js
require('registry/vis_types')
.register(function SimpleHistoVisTypeProvider(Private) {
  
  // require the VislibVisType class
  var VislibVisType = Private(require('components/vislib_vis_type/VislibVisType'));

  // create and return the new visType
  return new VislibVisType({
    ...
  });

});
```

---

***Next:*** Check out [Creating a Vis](https://github.com/spalger/kibana/wiki/Creating-a-Vis) to actually use the new visType