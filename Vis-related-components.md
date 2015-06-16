# components/vis

| class | desc
| --- | ---
| `Vis` | Wraps `AggConfigs`, vis params, links to a VisType, and generally contains everything needed to render a visualization (except the data itself) - [source](https://github.com/elastic/kibana/blob/master/src/kibana/components/vis/vis.js)
| `VisType` | Abstract class, a vis type defines the parameters, methods, schemas, and renderbot - [source](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/_vis_type.js)
| `Renderbot` | Abstract class, a renderbot defines how a vis is combined with a DOM element and an elasticsearch response to generate a visualization. It is instantiated by the `<visualize>` using the `createRenderbot(vis, $el)` method on visType. - [source](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/_renderbot.js)
| `Schemas` | schemas define the different purposes that aggConfig objects can serve for a visualization. The Schemas class creates a set of schema objects - [source](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/_schemas.js)
| `Schema` | the objects created by the Schemas constructor. Each schema defines how many aggConfig objects with that schema can be created for a single vis, filters for compatible agg types, and the group the schema belongs to (metrics or buckets). An example of a schema definition can be found [here](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/vislib/histogram.js#L40-L47)
| `AggConfigs` | A collection of `AggConfig` objects, includes helpers for deserialization from url/state, serializing to elasticsearch DSL, finding specific `AggConfig`s. - [source](https://github.com/elastic/kibana/blob/master/src/kibana/components/vis/_agg_configs.js)
| `AggConfig` | Manages the configuration for a single aggregation. Each of the collapsible boxes in the visualize sidebar are essentially just `AggConfig` editors. - [source](https://github.com/elastic/kibana/blob/master/src/kibana/components/vis/_agg_config.js)

# components/template_vis_type

| class | desc
| --- | ---
| `TemplateVisType` | a simple extension of the `VisType` class, tells `<visualize>` to render a vis using the `TemplateRenderbot` - [source](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/template/template_vis_type.js)
| `TemplateRenderbot` | a templateRenderbot renders an elasticsearch response by injecting it into an angular template that is compiled into the body of a `<visualize>` directive. - [source](https://github.com/elastic/kibana/blob/master/src/kibana/plugins/vis_types/template/_template_renderbot.js)

# components/vislib_vis_type

| class | desc
| --- | ---
| `VislibVisType` | an extension of `VisType` that tells `<visualize>` to render a vis using the `VislibRenderbot` - [source](https://github.com/elastic/kibana/blob/master/test/unit/specs/plugins/vis_types/vislib/_renderbot.js)
| `VislibRenderbot` | a vislibRenderbot transforms an elasticsearch response (with help from the `agg_response` module) into a config object for the vislib and maintains the vislib's vis object, passing it new data and rebuilding it when necessary.