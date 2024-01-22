```javascript
document.getElementById('loadCsvButton').addEventListener('click', loadCsvFile);
document.getElementById('convertButton').addEventListener('click', convertToJSArray);

let csvData = null;

function loadCsvFile() {
    fetch('path/to/your/server/csv/file.csv')
        .then(response => {
            if (!response.ok) {
                throw new Error(`Network response was not ok: ${response.statusText}`);
            }
            return response.text();
        })
        .then(data => {
            csvData = data;
            console.log("CSV data loaded:", csvData);
        })
        .catch(error => {
            console.error('Error loading CSV file:', error);
        });
}

function convertToJSArray() {
    if (csvData) {
        const rows = csvData.split('\n');
        const resultArray = [];

        for (let i = 0; i < rows.length; i++) {
            const cells = rows[i].split(',');
            resultArray.push(cells);
        }

        displayJSArray(resultArray);
    } else {
        console.error("No CSV data loaded.");
    }
}

function displayJSArray(array) {
    const outputElement = document.getElementById('output');
    outputElement.innerText = JSON.stringify(array, null, 2);
}
```

>來源: chatGPT