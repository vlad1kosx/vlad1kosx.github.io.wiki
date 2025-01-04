<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Strona Główna - MovieVerse</title>
    <link rel="stylesheet" href="/styles/styles.css">
</head>
<body>
    <header>
        <div class="container">
            <h1><a href="index.html">MovieVerse</a></h1>
            <!-- Pole wyszukiwania -->
            <div class="search-container">
                <input type="text" id="searchInput" placeholder="Szukaj filmów...">
            </div>
        </div>
    </header>

    <main>
        <div class="container">
            <h2>Lista Filmów</h2>

            <!-- Lista filmów -->
            <div class="movie-list" id="movieList">
                <!-- Filmy będą dodawane tutaj -->
                <div class="movie">
                    <a href="/movies/tamteswieta.html">
                        <img src="/materials/z1fipqup.jpeg" alt="Film 1">
                        <p class="movie-title">Tamte święta</p>
                    </a>
                </div>
                <div class="movie">
                    <a href="movie2.html">
                        <img src="path/to/image2.jpg" alt="Film 2">
                        <p class="movie-title">Film 2</p>
                    </a>
                </div>
                <div class="movie">
                    <a href="movie3.html">
                        <img src="path/to/image3.jpg" alt="Film 3">
                        <p class="movie-title">Film 3</p>
                    </a>
                </div>
                <!-- Inne filmy -->
            </div>
        </div>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2025 MovieVerse. Wszystkie prawa zastrzeżone.</p>
        </div>
    </footer>

    <script src="/js/script.js"></script>
</body>
</html>
