# projeto-da-rayssa-
protegendo o meio ambiente para a segurança e preservação do planeta
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flashcards: Preservando o Planeta</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #e8f5e9; /* Verde bem claro */
            color: #2e7d32; /* Verde escuro */
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 40px 20px;
        }

        h1 {
            margin-bottom: 10px;
            text-align: center;
        }

        p.subtitle {
            margin-bottom: 40px;
            color: #4caf50;
            text-align: center;
            font-weight: 500;
        }

        /* Container dos Flashcards */
        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            max-width: 1200px;
        }

        /* Estrutura do Flashcard */
        .flashcard {
            background-color: transparent;
            width: 280px;
            height: 350px;
            perspective: 1000px; /* Efeito 3D */
            cursor: pointer;
        }

        /* O "esqueleto" que vai girar */
        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }

        /* Giro ao passar o mouse */
        .flashcard:hover .card-inner {
            transform: rotateY(180deg);
        }

        /* Frente e Verso comuns */
        .card-front, .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden; /* Esconde o verso enquanto gira */
            backface-visibility: hidden;
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.1);
        }

        /* Estilo da Frente */
        .card-front {
            background-color: #ffffff;
            border: 3px solid #81c784;
        }

        .card-front .icon {
            font-size: 50px;
            margin-bottom: 20px;
        }

        .card-front h3 {
            font-size: 22px;
            color: #1b5e20;
        }

        /* Estilo do Verso */
        .card-back {
            background-color: #4caf50;
            color: white;
            transform: rotateY(180deg);
            font-size: 18px;
            line-height: 1.5;
        }
