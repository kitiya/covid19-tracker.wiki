### [Change label font color](https://github.com/recharts/recharts/issues/720)
```jsx
// 1st example
<Bar
  dataKey="cases"
  fill="#ec407a"
  label={{ position: "top", fill: "#666666", fontSize: 14 }}
></Bar>
```

```jsx
// 2nd example
<Label 
  angle={270} position='insideLeft' offset={10}
  value=" TA / Pouls"
  style={{ textAnchor: 'middle', fontSize: '80%', fill: 'rgba(0, 0, 0, 0.87)' }}
>
```


### [Custom legend labels](https://stackoverflow.com/questions/44413185/custom-legend-labels-in-my-rechart-chart) in my rechart chart
In your `Line`, `Bar` and `Area` add a `name` attribute. The legend will pick this up automatically.
``` jsx
<Line name="pv of pages" type="monotone" dataKey="pv" stroke="#8884d8" />
```


### How do you [display the XAxis with a date format](https://github.com/recharts/recharts/issues/815)
```jsx
<XAxis dataKey="name" tickFormatter={this.formatXAxis}/>

formatXAxis = (tickItem) => { // do something to format tick label }
```