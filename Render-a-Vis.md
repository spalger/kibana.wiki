Once you have [created a vis object](Creating-a-Vis) you almost certainly want to use it to visualize some data, and luckily that's what vis objects do best :clap:

Before rendering data, we need to get some data. The easiest way to do this is with the elasticsearch client, which is registered in the kibana module as `es`. Once we acquire the `es` service, we can fire off a search request, passing in the aggs from the vis.

```js
require('modules').get('kibana')
.directive('myFancyDirective', function (es) {
  return {
    scope: {
      vis: '='
    },
    template: '<visualize vis="vis" es-resp="resp"></visualize>',
    link: function ($scope) {

      es.search({
        index: indexPattern.id,
        body: {
          query: {
            query_string: {
              query: 'something witty'
            }
          },
          aggs: vis.aggs.toDsl()
        }
      })
      .then(function (resp) {
        $scope.resp = resp;
      })

    }
  }
})
```

And that's it! :tada:

---

***Next:*** Try fiddling with a visualization in a simple kibana sandbox app - https://github.com/spalger/vis-walk-through-example

Have fun!
