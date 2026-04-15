Welcome to the WilliamsXElieza wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Elieza!</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #FFB6C1, #FF69B4);
            color: #fff;
            overflow: hidden;
        }
        .title {
            text-align: center;
            font-size: 4em;
            animation: bounce 1s infinite;
        }
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {
                transform: translateY(0);
            }
            40% {
                transform: translateY(-30px);
            }
            60% {
                transform: translateY(-15px);
            }
        }
        .countdown {
            text-align: center;
            font-size: 2em;
        }
        .gallery {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            margin: 20px;
        }
        .gallery img {
            width: 200px;
            height: 200px;
            margin: 10px;
            border-radius: 10px;
            transition: transform 0.2s;
        }
        .gallery img:hover {
            transform: scale(1.05);
        }
        .love-message {
            text-align: center;
            font-size: 1.5em;
            margin: 20px;
        }
        .hearts {
            text-align: center;
        }
        .heart {
            display: inline-block;
            font-size: 2em;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .heart:hover {
            transform: scale(1.2);
        }
    </style>
</head>
<body>

    <div class="title">Happy Birthday Elieza!</div>
    <div class="countdown" id="countdown"></div>
    
    <div class="gallery">
        <img src="photo1.jpg" alt="Elieza Photo 1">
        <img src="photo2.jpg" alt="Elieza Photo 2">
        <img src="photo3.jpg" alt="Elieza Photo 3">
        <!-- Add more images as necessary -->
    </div>
    
    <div class="love-message">We love you, Elieza! Happy Birthday!</div>
    
    <div class="hearts">
        <span class="heart">❤️</span>
        <span class="heart">💖</span>
        <span class="heart">💕</span>
    </div>
    
    <script>
        const countdownDate = new Date("April 17, 2026 00:00:00").getTime();
        const countdownFunction = setInterval(function() {
            const now = new Date().getTime();
            const distance = countdownDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("countdown").innerHTML = days + "d " + hours + "h " + minutes + "m " + seconds + "s ";

            if (distance < 0) {
                clearInterval(countdownFunction);
                document.getElementById("countdown").innerHTML = "HAPPY BIRTHDAY ELIEZA!";
                // Trigger confetti here if desired
            }
        }, 1000);
    </script>

</body>
</html>
