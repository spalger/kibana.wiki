So you want (have) to learn more about how visualizations are build in Kibana? You are in the right place.

This goal of this walk-through is to explain just about everything happening in [this example app](https://github.com/spalger/wiki-example-app/blob/master/index.js). It talks about what a visType is, [how they are made](Creating-a-VisType), how they are used to [create a vis](Create-a-Vis), and [how a vis is rendered](Render-a-Vis) into the DOM.

## example app

```
git clone git@github.com:spalger/wiki-example-app.git src/kibana/plugins/wiki-example-app
grunt dev
```

Before starting, checkout this repo in your `src/kibana/plugins` directory and restart the dev server.