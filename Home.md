<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Platforma Wideo</title>
    <style>
        /* Загальні стилі */
        body {
            font-family: 'Arial', sans-serif;
            background-color: #121212;
            color: white;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #111;
            padding: 20px;
            text-align: center;
        }

        header h1 a {
            text-decoration: none;
            color: #fff;
            font-size: 2rem;
        }

        #searchInput {
            padding: 10px;
            width: 300px;
            margin-top: 10px;
            font-size: 1rem;
            background-color: #333;
            color: white;
            border: none;
            border-radius: 5px;
        }

        .movie-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            margin-top: 20px;
        }

        .movie {
            width: 180px;
            background-color: #222;
            margin: 10px;
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            transition: transform 0.3s ease;
        }

        .movie img {
            width: 100%;
            height: auto;
            border-radius: 5px;
        }

        .movie:hover {
            transform: scale(1.1);
        }

        footer {
            background-color: #111;
            color: #fff;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>
<body>
    <header>
        <h1><a href="index.html">Platforma Wideo</a></h1>
        <input type="text" id="searchInput" placeholder="Szukaj filmu..." onkeyup="searchMovies()">
    </header>

    <main>
        <div class="movie-list" id="movieList">
            <div class="movie">
                <img src="tamte-swieta.jpg" alt="Tamte Święta">
                <p class="movie-title">Tamte Święta</p>
            </div>
            <div class="movie">
                <img src="inna-opowiesc.jpg" alt="Inna Opowieść">
                <p class="movie-title">Inna Opowieść</p>
            </div>
            <div class="movie">
                <img src="gwiazdy.jpg" alt="Gwiazdy">
                <p class="movie-title">Gwiazdy</p>
            </div>
        </div>
    </main>

    <footer>
        <p>&copy; 2025 Platforma Wideo. Wszystkie prawa zastrzeżone.</p>
    </footer>

    <script>
        const movies = [
            { title: "Tamte Święta", image: "tamte-swieta.jpg" },
            { title: "Inna Opowieść", image: "inna-opowiesc.jpg" },
            { title: "Gwiazdy", image: "gwiazdy.jpg" }
        ];

        function searchMovies() {
            const searchInput = document.getElementById('searchInput').value.toLowerCase();
            const movieList = document.getElementById('movieList');
            
            // Очищуємо список фільмів перед виведенням результатів
            movieList.innerHTML = '';

            const filteredMovies = movies.filter(movie => movie.title.toLowerCase().includes(searchInput));

            // Якщо знайдені фільми, додаємо їх до списку
            filteredMovies.forEach(movie => {
                const movieElement = document.createElement('div');
                movieElement.classList.add('movie');

                const movieImage = document.createElement('img');
                movieImage.src = movie.image;
                movieImage.alt = movie.title;

                const movieTitle = document.createElement('p');
                movieTitle.classList.add('movie-title');
                movieTitle.textContent = movie.title;

                movieElement.appendChild(movieImage);
                movieElement.appendChild(movieTitle);
                movieList.appendChild(movieElement);
            });
        }
    </script>
</body>
</html>
