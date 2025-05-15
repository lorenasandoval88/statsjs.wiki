### PCA plot code in one line:

`const sdk = await import("https://episphere.github.io/statsJs/sdk.js").pca.plot()`

#### Optionally, provide parameters:

```sdk.pca.plot({data:scores, divId:"someId"})```

#### parameters include:

```{divid: "divid", data: data, width: width, height: height, colors:["red", "blue", "green"]}```

#### data format(JSON):

```[0:{sepal_length: 5.1, sepal_width: 3.5, petal_length: 1.4, petal_width: 0.2, species: 'setosa'}
1: {sepal_length: 4.9, sepal_width: 3, petal_length: 1.4, petal_width: 0.2, species: 'setosa'}
2: {sepal_length: 4.7, sepal_width: 3.2, petal_length: 1.3, petal_width: 0.2, species: 'setosa'}
3: {sepal_length: 4.6, sepal_width: 3.1, petal_length: 1.5, petal_width: 0.2, species: 'setosa'}]```

---


![image](https://github.com/user-attachments/assets/fab5726d-c74b-4920-b68a-a5bed905d0a6)





