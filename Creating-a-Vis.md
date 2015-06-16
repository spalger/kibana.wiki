To show how creating a visualization works we will be creating this visualization, but with code!

![line chart - average bytes over time](http://i.imgur.com/V4cxLLf.png)

## pick a visType
Just like in the visualize app, the first step to creating a vis is picking a visType. We can either [create a custom visType](https://github.com/spalger/kibana/wiki/Creating-a-VisType) or use one in the visTypes registry.

To get one from the registry we require the visTypes registry as a private module and reference the visType by it's `name`.

```js
// in order to get visTypes out of the registry we need to
// pass it to the private module loader
var visTypes = Private(require('registry/vis_types'));

// then we can read all of the visTypes by name
var visType = visTypes.byName.line;
```

## identify our index pattern
A familiar second step, we next pick an index pattern. In most cases the index pattern is chosen externally by the user, but if you need to load the index pattern manually the `indexPatterns` service makes that simple.

```js
// the indexPatterns service is registered in the "kibana" angular module.
indexPatterns.get('logstash-*').then(function (indexPattern) {
  nextStep(indexPattern);
});
```

## choose our aggregations
Next, we need to choose what the aggregations for our vis will be. In order to make the visualization above we will use a `date_histogram` on `@timestamp` for the x-axis and an `avg` on `bytes` for the y-axis:

```js
var aggs = [
  {
    type: 'avg',
    schema: 'metric',
    params: {
      field: 'bytes'
    }
  },
  {
    type: 'date_histogram',
    schema: 'segment',
    params: {
      field: '@timestamp'
    }
  }
]
```

## voila!

All that's left is to combine everything and pass it to the [`Vis` constructor](https://github.com/elastic/kibana/blob/master/src/kibana/components/vis/vis.js):
```js
var vis = new Vis(indexPattern, {
  type: visTypes.byName.line,
  aggs:  [
    {
      type: 'avg',
      schema: 'metric',
      params: {
        field: 'bytes'
      }
    },
    {
      type: 'date_histogram',
      schema: 'segment',
      params: {
        field: '@timestamp'
      }
    }
  ]
});
```

## there has to be an easier way

So, building a vis isn't easy enough for you? If you would like to simplify building a vis, or want to start from one of your saved visualizations
 1. load a visualization in visualize
 2. copy it's state from the "debug" section of the spy panel
   ![copy vis state](http://i.imgur.com/pa3O50w.png)
 3. Use the vis state as the second argument to the `Vis` constructor.
 4. :moneybag: profit :moneybag: :ship: 

---

***Next:*** [Render your vis object](https://github.com/spalger/kibana/wiki/Render-a-Vis) with the visualize directive