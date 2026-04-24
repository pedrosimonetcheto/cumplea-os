<!doctype html>
<html lang="es">
    <head>
    <meta charset="utf-8">
    <title>FELIZ CUMPLE AÑOS BREN</title>
    <style>
        body {
            margin:0 ;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            font-family:arial, sans-serif;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            text-align: center;
            max-width: 350px;
        }
        h1 {
            color:#ff4d6d;
            margin-bottom: 10px;
        }
        p{
            color:#555;
            font-size:18px;
        }
        .balloons {
            font-size: 40px;
            margin-bottom:15px;
            animation: float 2s infinite eaase-in-out;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        .btn {
            margin-top: 15px;
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            background: #ff4d6d;
            color: white;
            font-size: 16px;
            cursor: pointer;
        }
        .btn:hover {
            background: #e63950;
        }
    </style>
    </head>
    <body>
        <div class="card">
            <div class="balloons">🎈🎉</div>
            <h1>¡Feliz Cumpleaños, Bren!</h1>
            <p>espero que siempre seas feliz y que sepas que siempre voy a estar orgulloso de la persona, la gran madre y hermana que sos, siempre voy a estar para vos y te quiero mucho, espero que hayas un hermoso día y que cumplas muchos más</p>
            <button class="btn" onclick="alert('¡Feliz Cumpleaños, Bren!')">¡Felicidades!</button>
        </div>
        <script>
            function mesaje() {
                alert("espero que siempre seas feliz y que sepas que siempre voy a estar orgulloso de la persona, la gran madre y hermana que sos, siempre voy a estar para vos y te quiero mucho, espero que hayas un hermoso día y que cumplas muchos más");
            }
        </script>
    </body>
