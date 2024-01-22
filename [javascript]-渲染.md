```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSV搜尋</title>
</head>
<body>
    <input type="text" id="searchInput" placeholder="輸入搜尋關鍵字">
    <button onclick="searchCSV()">搜尋</button>
    <div id="resultContainer"></div>

    <script>
        function searchCSV() {
            var searchKeyword = document.getElementById('searchInput').value.toLowerCase();

            // 假設csvData是你的CSV檔案內容，這裡僅作示範
            var csvData = `姓名,年齡,城市
                           張三,25,台北
                           李四,30,台中
                           王五,28,高雄`;

            var rows = csvData.split('\n');
            var result = [];

            for (var i = 0; i < rows.length; i++) {
                var cells = rows[i].split(',');
                var found = false;

                for (var j = 0; j < cells.length; j++) {
                    if (cells[j].toLowerCase().includes(searchKeyword)) {
                        found = true;
                        break;
                    }
                }

                if (found) {
                    result.push(rows[i]);
                }
            }

            renderResults(result);
        }

        function renderResults(results) {
            var resultContainer = document.getElementById('resultContainer');
            resultContainer.innerHTML = ''; // 清空先前的內容

            if (results.length === 0) {
                resultContainer.innerText = '沒有找到符合搜尋條件的結果。';
            } else {
                for (var i = 0; i < results.length; i++) {
                    var resultHTML = `
                        <div class="result-item">
                            <h3>結果 ${i + 1}</h3>
                            <p>${results[i]}</p>
                            <!-- 在這裡添加更多複雜的 HTML 結構 -->
                        </div>
                    `;
                    resultContainer.innerHTML += resultHTML;
                }
            }
        }
    </script>
</body>
</html>
```

>來源: chatGPT