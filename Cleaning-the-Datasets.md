Every raw dataset contains data that cannot be used. Think of values that are missing, data types other than those that can be used or data that has been misinterpreted. For this reason, it is important to 'clean up' data before it can be visualized.

## Example Dataset
To first see how data can be cleaned up, a test dataset was used to practice with. The dataset used for this was a survey completed by 93 CMD-students of the Information Design Course in which many different types of questions were asked. For example, it contained questions such as "What is your eye color?", "When were you born?" and "How many times a year do you use drugs?". Since I already knew a little bit about cleaning the data, I started cleaning up one of the more difficult columns: **the eye color**.

First, I started fetching the dataset in my code. This actually went wrong right away: I couldn't quite get my local server up and running. Because I followed block tech in year 2 of CMD, I already had a node server, only I could not show the data to the console of my html page at that time. Fortunately, the day after @razpudding explained in a lecture how I could best use a local server for this project without having to create an entire node app. Because Python is already installed on most macbooks, I could use the code below in my terminal to start a local python server:
```terminal
$ python -m SimpleHTTPServer 8800
```

After this I started to load the JSON data (which Jonah had made from the excel file) using an async function:
```javascript
let fetchJSONdata = async () => {
  const response = await fetch('../data/userData.json');
  const data = await response.json();
  return data;
}

fetchJSONdata().then(fullData => {
  console.log('Data is loaded!');
})
```


Then I used the method **.map()** to create an array of all the eye colors of the dataset. I have shown this map method below. It can be seen that of the total dataset (*fullData*) I returned all values from the column 'eyeColor'. I saved this in the variable **allEyeColours**:
```javascript
let allEyeColours = fullData.map((value) => {
  return value.oogKleur;
});
```
After this I wanted to remove all hash marks from the values. I did this by using the **.replace()** and **.filter()** method. From the array with all eye colors (*allEyeColours*) I filtered on the colors that have a '#' and replaced it with "".
```javascript
let newEyeColours = allEyeColours.filter(colour => colour.replace("#", ));
```
After this I found out that .filter() was not the right method for this. This is because .filter() only returns a value in an array if the conditions are true [Source](https://www.freecodecamp.org/news/javascript-map-reduce-and-filter-explained-with-examples/). The correct method for this is the .map () where I loop through each value and adjust the value slightly (changing "#" to ""). For this reason I changed the .filter() to the .map().