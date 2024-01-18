### Frontend Setup

Run: `npm run start:dev`

Additional information for configuring your setup environments

[Azure Devops Url](https://dev.azure.com/jstuve-dev/)

```
manifest.json
{
...
"baseUri: "https://localhost:3000"
...
}
```


```
webpack.config
{
...
    devtool: 'inline-source-map',
    entry: `${APP_DIR}/index.tsx`,
    devServer: {
      https: true,
      port: 3000,
      static: {
        directory: path.join(__dirname),
      }
    },
    output: {
      path: BUILD_DIR,
      publicPath: '/dist/',
      filename: './reflect-bundle.js',
    }
...
}
```