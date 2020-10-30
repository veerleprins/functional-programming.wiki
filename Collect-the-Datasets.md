To be able to work with the datasets, they must first be loaded into the code. To be able to do this, a server must be used as data must be retrieved.

### Survey dataset
First of all, of course, I started with the survey data of the CMD-students who followed the information design semester. This was an excel file. Fortunately, [Jonah Meijers](https://github.com/theonejonahgold) had already converted this to a JSON file so that it is easier to load it into the code.

To load this dataset I started by setting up a local server. I tried this by using my node for this. Because of block tech I have already worked with a node server. Only this didn't quite work the way I wanted. I saw nothing in my console, but I did see in the terminal. With the help of Lauren's explanation I started a local server via python. 
I started with the code below: 
``` $ node script.js```

Because I couldn't get anything in the console, I used the local python server that Laurens told about:
``` $ python -m SimpleHTTPServer 8800```

Because of this I suddenly saw my output in the console. So I started with the script that I have shown below.

```javascript
let fetchJSONdata = async () => {
  const response = await fetch('../data/userData.json');
  const data = await response.json();
  return data;
}

fetchJSONdata().then(fullData => {
  console.log('Data is loaded!');
  console.log(fullData);
})
```

Since this code was still very illogical (the workflow is not good and I used a variable that were unnecessary) I changed this to the code below. This shows that the workflow has been improved (at the top of the function that is called and at the bottom of the function itself). I also wrote the function names in a more general way so that I could use this function more often when I start using multiple datasets.   

Furthermore, I use a global variable 'endpoint' so that I don't have to go through all of my code when it changes later.
It can also be seen that I am using an async await function. This is because I have worked with this before in block tech and I personally find this more pleasant and cleaner to read than promises.

```javascript
const endpoint = '../data/userData.json';

fetchAllData(endpoint)
  .then(fullData => {
    console.log("Data is loaded!");
    console.log(fullData);
  })

async function fetchAllData (url) {
  const response = await fetch(url);
  return await response.json();
}
```


### RDW datasets
Now that I have learned more about loading datasets, I started looking at the datasets I need for my final visualization.