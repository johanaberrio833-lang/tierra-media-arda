<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Crónicas de Arda · Atlas de la Tierra Media y Aventura 3D</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Alegreya:ital,wght@0,400;0,700;1,400&family=Grenze+Gotisch:wght@500;600;700&family=Uncial+Antiqua&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    if (window.tailwind) {
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: {
              cinzel: ['"Grenze Gotisch"', 'Georgia', 'serif'],
              decorative: ['"Uncial Antiqua"', 'Georgia', 'serif'],
              garamond: ['Alegreya', 'Georgia', 'serif'],
            },
            colors: {
              parchment: {
                50: '#f6ebce',
                100: '#ecdcb4',
                200: '#e6d3a3',
                300: '#d4be8a',
                800: '#243a36',
                900: '#1a2b28',
                950: '#14211f',
              },
              arda: {
                gold: '#e3b451',
                crimson: '#a2382c',
                emerald: '#5f9a94',
                ink: '#1b2a27'
              }
            }
          }
        }
      };
    }
  </script>

  <style>
    :root {
      color-scheme: dark;
      --fondo: #14211f;
      --panel: #1a2b28f2;
      --panel-claro: #243a36;
      --linea: #e9d6a62e;
      --pergamino: #ecdcb4;
      --pergamino-2: #f6ebce;
      --marco: #e6d3a3;
      --tinta: #1b2a27;
      --texto: #efe4c6;
      --texto-suave: #b9b797;
      --oro: #e3b451;
      --rubia: #a2382c;
      --rubia-clara: #b94638;
      --verdin: #5f9a94;
      --mar-hondo: #2c6070;
      --mar: #4e8b8f;
      --mar-orilla: #8ebfb2;
      --rio: #5c9ea5;
      --rio-borde: #2c5358;
      --camino: #f0dcae;
      --camino-borde: #6b4a2c;
      --titulo: 'Grenze Gotisch', Georgia, serif;
      --cuerpo: 'Alegreya', Georgia, serif;
      --manuscrito: 'Uncial Antiqua', Georgia, serif;
      --radio: 4px;
    }

    * { box-sizing: border-box; min-width: 0; }
    html { background: var(--fondo); }
    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--fondo);
      background-image: radial-gradient(90% 60% at 80% 0%, #28453f, var(--fondo) 70%);
      background-attachment: fixed;
      color: var(--texto);
      font: 17px/1.5 var(--cuerpo);
      overflow-x: hidden;
    }

    h1, h2, h3, .font-cinzel {
      font-family: var(--titulo);
      font-weight: 600;
      line-height: 1.08;
      text-wrap: balance;
    }
    .manuscrito, .font-decorative { font-family: var(--manuscrito); }
    :focus-visible { outline: 2px solid var(--oro); outline-offset: 2px; }

    .panel-arda {
      background: var(--panel);
      border: 1px solid var(--linea);
      border-radius: var(--radio);
      box-shadow: 0 10px 34px #0007;
    }

    .parchment-bg, .hoja {
      background-color: var(--pergamino);
      background-image:
        radial-gradient(ellipse at center, rgba(246, 235, 206, 0.72) 0%, rgba(236, 220, 180, 0.45) 70%, rgba(168, 134, 78, 0.35) 100%),
        repeating-linear-gradient(45deg, rgba(27, 42, 39, 0.025) 0px, rgba(27, 42, 39, 0.025) 2px, transparent 2px, transparent 6px);
      color: var(--tinta);
      border-radius: var(--radio);
      box-shadow: inset 0 0 65px #0002, 0 12px 40px #0009;
    }

    .parchment-dark {
      background-color: var(--marco);
      background-image: linear-gradient(to bottom, rgba(246, 235, 206, 0.55), rgba(196, 168, 114, 0.35));
      color: var(--tinta);
      box-shadow: inset 0 0 16px rgba(27, 42, 39, 0.14);
    }

    .boton-rubia {
      min-height: 42px;
      padding: 6px 16px;
      border: 0;
      border-radius: 3px;
      background: var(--rubia);
      color: #fff3da;
      font-weight: 700;
      transition: background 0.16s ease, transform 0.16s ease;
    }
    .boton-rubia:hover { background: var(--rubia-clara); }

    .boton-secundario {
      min-height: 40px;
      padding: 6px 14px;
      border: 1px solid var(--linea);
      border-radius: 3px;
      background: #24393595;
      color: var(--texto);
      transition: background 0.16s ease;
    }
    .boton-secundario:hover { background: #33504a; }

    .ficha-tag {
      display: inline-flex;
      align-items: center;
      min-height: 32px;
      padding: 3px 10px;
      border: 1px solid #1b2a2744;
      border-radius: 3px;
      background: var(--pergamino-2);
      color: var(--tinta);
      transition: all 0.15s ease;
    }
    .ficha-tag:hover {
      border-color: var(--rubia);
      background: #fff7e0;
    }

    .capa-toggle {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 5px 10px;
      border: 1px solid #1b2a2738;
      border-radius: 3px;
      background: #14211f12;
      color: var(--tinta);
      font-weight: 700;
      cursor: pointer;
      user-select: none;
    }
    .capa-toggle u {
      position: relative;
      display: inline-block;
      width: 32px;
      height: 17px;
      border: 1px solid #1b2a2755;
      border-radius: 9px;
      background: #1b2a2733;
      text-decoration: none;
    }
    .capa-toggle u::after {
      content: '';
      position: absolute;
      left: 2px;
      top: 2px;
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: var(--pergamino-2);
      transition: 0.15s;
    }
    .capa-toggle.active u { background: var(--
