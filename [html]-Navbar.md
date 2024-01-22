```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Navbar Bootstrap樣版</title>
    <meta charset="UTF-8">
    <!-- 響應式網站 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Boostrap 導入程式 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-+0n0xVW2eSR5OomGNYDnhzAbDsOXxcvSN1TPprVMTNDbiYZCxYbOOl7+AMvyTG2x" crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-gtEjrD/SeCtmISkJkNUaaKMoLD0//ElJ19smozuHV6z3Iehds+3Ulb9Bn9Plx0x4" crossorigin="anonymous"></script>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-light">
        <div class="container-fluid">
            <!-- logo -->
            <a class="navbar-brand"> Dr.素材庫</a>
            <!-- phone -->
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#linkbar">
                <span class="navbar-toggler-icon"></span>
            </button>
            <!-- computer -->
            <div class="collapse navbar-collapse" id="linkbar">
                <!-- contain -->
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#">home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">material</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">article</a>
                    </li>
                </ul>
                <!-- right -->
                <form class="d-flex">
                    <input class="form-control me-2" type="search" placeholder="search">
                    <button class="btn btn-success" type="submit">search</button>
                </form>
            </div>
        </div>
    </nav>
</body>
</html>
```

> 來源: cwc channel