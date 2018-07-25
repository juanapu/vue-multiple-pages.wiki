# tips
- js

modify publicPath : '../'
  
 ```p
 const config = {
  entry: entries,
  output: {
    path: resolve(__dirname, '../dist'),
    filename: 'assets/js/[name].js',
    publicPath: '../'
  }
  ```
- img

modify static url path to 'dist/assets/xxx'
```p
  imgUrl="`../src/assets/img/47af74a3321c33af3561db17be74c0c150e98ac8.png`"
```