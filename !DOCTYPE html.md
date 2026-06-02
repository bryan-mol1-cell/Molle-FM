<!DOCTYPE html>  
<html lang="nl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>MOLLE FM – Live Radio</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 0;  
            background: #0a0a0a;  
            color: #fff;  
            font-family: 'Arial', sans-serif;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            min-height: 100vh;  
        }  
        .player-container {  
            width: 90%;  
            max-width: 600px;  
            background: #111;  
            padding: 40px;  
            border-radius: 14px;  
            box-shadow: 0 0 25px rgba(0,0,0,0.6);  
            text-align: center;  
        }  
        .logo {  
            width: 70%;  
            max-width: 280px;  
            margin-bottom: 25px;  
        }  
        h1 {  
            font-size: 26px;  
            margin-bottom: 10px;  
            letter-spacing: 1px;  
        }  
        .status {  
            font-size: 14px;  
            color: #0f0;  
            margin-bottom: 20px;  
        }  
        audio {  
            width: 100%;  
            margin-top: 20px;  
            border-radius: 8px;  
        }  
        .nowplaying {  
            margin-top: 20px;  
            font-size: 15px;  
            color: #bbb;  
        }  
    </style>  
</head>  
<body>  
  
<div class="player-container">  
  
    <img src="mollefm-logo.png" alt="MOLLE FM Logo" class="logo">  
  
    <h1>MOLLE FM – Live Radio</h1>  
    <div class="status">🔴 Live</div>  
  
    <audio controls autoplay>  
        <source src="https://jouw-stream-url:8000/stream" type="audio/mpeg">  
        Je browser ondersteunt de audioplayer niet.  
    </audio>  
  
    <div class="nowplaying" id="nowplaying">Huidig nummer: Laden...</div>  
</div>  
  
<script>  
async function updateNowPlaying() {  
    try {  
        const response = await fetch('https://jouw-stream-url:8000/status-json.xsl');  
        const data = await response.json();  
        const title = data.icestats.source.title || "Onbekend";  
        document.getElementById('nowplaying').innerText = "Huidig nummer: " + title;  
    } catch (e) {  
        document.getElementById('nowplaying').innerText = "Huidig nummer: Niet beschikbaar";  
    }  
}  
setInterval(updateNowPlaying, 5000);  
updateNowPlaying();  
</script>  
  
</body>  
</html>  
