在你提供的程式碼中，有一點小錯誤。`then` 方法的回調函數接收的是一個 `response` 對象，而不是直接的 `data`。你需要使用 `response.json()` 來解析 JSON 格式的數據。以下是修正後的程式碼：

```javascript
fetch('https://api.example.com/data')
    .then(response => {
        // 檢查 HTTP 響應是否成功
        if (!response.ok) {
            throw new Error(`Network response was not ok: ${response.statusText}`);
        }
        // 解析 JSON 數據
        return response.json();
    })
    .then(data => {
        // 在這裡處理從伺服器獲取的數據
        console.log(data);
    })
    .catch(error => {
        // 處理錯誤
        console.error('Fetch error:', error);
    });
```

這樣的程式碼確保在成功獲取數據時進行處理，並在發生錯誤時進行錯誤處理。如果你確定伺服器的回應始終是 JSON 格式的，也可以省略對 `response.ok` 的檢查。