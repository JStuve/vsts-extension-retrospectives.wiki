### Frontend Setup

Run: `npm run start:dev`

Additional information for configuring your setup environments

[Azure Devops Url](https://dev.azure.com/jstuve-dev/)

```
webpack.config
{
...
    devtool: 'inline-source-map',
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