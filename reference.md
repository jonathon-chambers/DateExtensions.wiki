Return [[Home|home]]

# Reference
## Methods
* Current Quarter Methods
    * [startOfMonth()](#startOfMonth)
    * [endOfMonth()](#endOfMonth)
    * [currentQ()](#currentQ)
    * [firstMonthOfQ()](#firstMonthOfQ)
    * [lastMonthOfQ()](#lastMonthOfQ)
    * [startOfQ()](#startOfQ)
    * [endOfQ()](#endOfQ)
___
* Next Quarter Methods
    * [startOfNextQ()](#startOfNextQ)
    * [endOfNextQ()](#endOfNextQ)
    * [firstMonthOfNextQ()](#firstMonthOfNextQ)
___
* Last Quarter Methods
    * [startOfLastQ()](#startOfLastQ)
    * [endOfLastQ()](#endOfLastQ)
___
* Quarter helper methods
    * [prettyQYear()](#prettyQYear)
    * [prettyQ()](#prettyQ)

## Method Reference
### startOfMonth() <a id="startOfMonth"></a>
#### Description
Get the start of the dates month
#### Output
Type : Date

The start of the month
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var firstOMonth = d.startOfMonth(); // The first of the month
console.log(firstOMonth); // Sat Apr 01 2017 00:00:00 GMT+0100 (BST)
```
___
### endOfMonth() <a id="endOfMonth"></a>
#### Description
Get the end of the dates month
#### Output
Type : Date

The end of the month
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var lastOMonth = d.endOfMonth(); // The first of the month
console.log(lastOMonth); // Sun Apr 30 2017 00:00:00 GMT+0100 (BST)
```
___
### currentQ() <a id="currentQ"></a>
#### Description
Get the current quarter
For the default setup of quarters and where the months fall refer to [Default Quarters](#qTable)

#### Output
Type : Integer

The current quarter
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var q = d.currentQ(); // The quarter
console.log(q); // 2
```
___
### firstMonthOfQ() <a id="firstMonthOfQ"></a>
#### Description
Get the first month of the quarter
#### Output
Type : Integer

The zero index value of the first month in the quarter. See [Month index reference](#monthRef) for details.
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var firstMonthOQ = d.firstMonthOfQ(); // The first month in quarter
console.log(firstMonthOQ); // 3
```
___
### lastMonthOfQ() <a id="lastMonthOfQ"></a>
#### Description
Get the end of the dates month
#### Output
Type : Int

The zero index value of the last month in the quarter. See [Month index reference](#monthRef) for details.
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var lastMonthOQ = d.lastMonthOfQ(); // The last month in quarter
console.log(lastMonthOQ); // 5
```
___
### startOfQ() <a id="startOfQ"></a>
#### Description
Get the end of the dates month
#### Output
Type : Date

The end of the month
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var lastOMonth = d.endOfMonth(); // The first of the month
console.log(lastOMonth); // Sun Apr 30 2017 00:00:00 GMT+0100 (BST)
```
___
### endOfQ() <a id="endOfQ"></a>
#### Description
Get the end of the dates month
#### Output
Type : Date

The end of the month
#### Example
```javascript
var d = new Date(); // The current date
console.log(d); // Wed Apr 19 2017 14:05:50 GMT+0100 (BST)
var lastOMonth = d.endOfMonth(); // The first of the month
console.log(lastOMonth); // Sun Apr 30 2017 00:00:00 GMT+0100 (BST)
```

### Additional References <a id="addRef"></a>
#### Default quarters <a id="qTable"></a>

| From | To | Quarter |
| --- | --- | ---: |
| Jan 1 | Mar 31 | 1 |
| April 1 | June 30 | 2 |
| July 1 | Sept 30 | 3 |
| Oct 1 | Dec 31 | 4 |

#### Month Numbering <a id="monthNum"></a>

| Month | Index |
| --- | ---: |
| Jan | 0 |
| Feb | 1 |
| Mar | 2 |
| Apr | 3 |
| May | 4 |
| June | 5 |
| July | 6 |
| Aug | 7 |
| Sept | 8 |
| Oct | 9 |
| Nov | 10 |
| Dec | 11 |

For more information for Months in javascript please refer to:
* [W3Schools - Date.getMonth()](https://www.w3schools.com/jsref/jsref_getmonth.asp)
* [MDN - Date.prototype.getMonth()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getMonth)

