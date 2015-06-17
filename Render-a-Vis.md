Once you have [created a vis object](Creating-a-Vis) you almost certainly want to use it to visualize some data, and luckily that's what vis objects do best :clap:

Before we can render data we need to get data, and the preferred way to do that is with the courier. There will be another walkthrough talking about the courier so I won't get into too much detail here, but the courier essentially wraps the elasticsearch.js client and ties it into things like the time picker, and allows us to federate searches into a single mget request.

The courier is available within the kibana angular module, and once you include it in your controller a searchSource will give you the search results you need to render your vis:

```js
/**
 * Excerpt taken from https://github.com/spalger/vis-walk-through-example/blob/master/vis-example-controller.js
 */

// build our vis
var visTypes = Private(require('registry/vis_types'));
var Vis = Private(require('components/vis/Vis'));
self.visType = visTypes.byName.line;
self.vis = new Vis(self.indexPattern, {
  type: self.visType,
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
        field: '@timestamp',
        interval: 'auto'
      }
    }
  ]
});

// build our searchSource
self.searchSource = new courier.SearchSource()
.set('index', self.indexPattern)
.set('size', 0)
.set('aggs', function () {
  // rather than pass in the dsl when creating the
  // searchSource, we pass a function that will be called
  // per request to create the dsl. This way, we can change things
  // based on the environment in which we a exectuing the query

  self.vis.requesting(); // see https://github.com/elastic/kibana/issues/4264
  return self.vis.aggs.toDsl();
});

// handle when the searchsource gets a response, set it on the controller
self.searchSource
.onResults(function (resp) {
  self.error = null;
  self.resp = resp;
});

// ...

```

And that's it! :tada:

---

***Next:*** Try fiddling with a visualization in a simple kibana sandbox app which you can install in kibana! — https://github.com/spalger/vis-walk-through-example

Have fun!
