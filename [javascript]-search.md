# [javascript] search 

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
    <div id="result"></div>

    <script>
        function searchCSV() {
            var searchKeyword = document.getElementById('searchInput').value.toLowerCase();

            // 假設csvData是你的CSV檔案內容，這裡僅作示範
            var csvData = `姓名,年齡,城市
                           張三,25,台北
                           李四,30,台中
                           李四,30,台中
                           李四,30,台中
                           李四,30,台中
                           李四,30,台中
                           李四,30,台中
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

            document.getElementById('result').innerText = result.join('\n');
        }
    </script>
</body>
</html>

```

>來源: chatGPT