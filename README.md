<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ghost Engine - Ultimate Edition</title>
    <style>
        :root { --accent: #ff8c00; --bg: #121212; --panel: #1e1e1e; }
        
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: var(--bg); color: white; padding: 20px; margin: 0; }
        .container { display: flex; flex-direction: column; gap: 15px; max-width: 1000px; margin: auto; height: 95vh; }
        
        /* Cabeçalho */
        .header { display: flex; justify-content: space-between; align-items: center; border-bottom: 2px solid var(--accent); padding-bottom: 10px; }
        input#titulo { background: transparent; border: none; color: var(--accent); font-size: 28px; font-weight: bold; outline: none; width: 70%; }
        .stats { font-size: 12px; color: #888; }

        /* Áreas de Texto */
        .editor-box { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; flex-grow: 1; min-height: 0; }
        
        textarea, #preview { 
            width: 100%; height: 100%; padding: 20px; border-radius: 12px; 
            box-sizing: border-box; font-size: 16px; border: 1px solid #333;
            overflow-y: auto; line-height: 1.6;
        }

        textarea { background: var(--panel); color: #ddd; resize: none; outline: none; font-family: 'Fira Code', monospace; }
        textarea:focus { border-color: var(--accent); }
        
        #preview { background: #ffffff; color: #1a1a1a; white-space: pre-wrap; }

        /* Estilização Interna do Preview */
        #preview h1 { border-bottom: 2px solid #eee; padding-bottom: 5px; color: #000; }
        #preview h2 { color: #333; font-size: 1.5rem; }
        #preview code { background: #f0f0f0; padding: 2px 6px; border-radius: 4px; font-family: monospace; color: #d63384; }
        #preview .code-block { background: #2d2d2d; color: #f8f8f2; padding: 15px; border-radius: 8px; display: block; font-family: monospace; margin: 10px 0; }
        #preview ul { padding-left: 20px; }
        
        h2.label { font-size: 12px; text-transform: uppercase; color: var(--accent); margin: 5px 0; letter-spacing: 2px; }

        @media (max-width: 768px) { .editor-box { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <input type="text" id="titulo" placeholder="Título da Nota..." autocomplete="off">
        <div class="stats">Palavras: <span id="wordCount">0</span> | <span id="status">Salvo localmente</span></div>
    </div>
    
    <div class="editor-box">
        <div>
            <h2 class="label">Markdown Editor</h2>
            <textarea id="editor" placeholder="Escreva algo... 
# Título 1
## Título 2
**Negrito** | *Itálico* | __Sublinhar__
- Item de lista
`código`
((/vermelho\ texto colorido\))"></textarea>
        </div>
        <div>
            <h2 class="label">Visualização</h2>
            <div id="preview"></div>
        </div>
    </div>
</div>

<script>
    const editor = document.getElementById('editor');
    const preview = document.getElementById('preview');
    const tituloInput = document.getElementById('titulo');
    const wordCount = document.getElementById('wordCount');
    const status = document.getElementById('status');

    const corMapa = {
        "vermelho": "red", "azul": "blue", "verde": "#2ecc71", "amarelo": "#f1c40f",
        "roxo": "#9b59b6", "laranja": "#e67e22", "rosa": "#e91e63", "cinza": "#95a5a6",
        "preto": "#000", "branco": "#fff", "ciano": "#00ffff", "lima": "#00ff00"
    };

    const parseMotor = (input) => {
        let html = input;

        // 1. Bloco de Código (```texto```)
        html = html.replace(/```([\s\S]*?)```/g, '<div class="code-block">$1</div>');

        // 2. Código simples (`texto`)
        html = html.replace(/`(.*?)`/g, '<code>$1</code>');

        // 3. Títulos (# e ##)
        html = html.replace(/^# (.*$)/gim, '<h1>$1</h1>');
        html = html.replace(/^## (.*$)/gim, '<h2>$1</h2>');

        // 4. Listas (- item)
        html = html.replace(/^\- (.*$)/gim, '<ul><li>$1</li></ul>');
        html = html.replace(/<\/ul>\s*<ul>/g, ''); // Corrige espaço entre itens da lista

        // 5. Estilos de texto
        html = html.replace(/\*\*(.*?)\*\*/g, '<b>$1</b>');
        html = html.replace(/\*(.*?)\*/g, '<i>$1</i>');
        html = html.replace(/__(.*?)__/g, '<u>$1</u>');

        // 6. Motor de Cores Customizado ((/cor\ texto\))
        html = html.replace(/\(\(\/(.*?)\\(.*?)\\\)\)/g, (match, p1, p2) => {
            const corD = p1.trim().toLowerCase();
            const corF = corMapa[corD] || corD;
            return `<span style="color: ${corF}">${p2}</span>`;
        });

        // 7. Quebra de linha
        html = html.replace(/\n/g, '<br>');

        return html;
    };

    const updateAll = () => {
        const text = editor.value;
        const titulo = tituloInput.value;
        
        // Renderiza
        preview.innerHTML = parseMotor(text);

        // Contador de palavras
        const words = text.trim() ? text.trim().split(/\s+/).length : 0;
        wordCount.innerText = words;

        // Auto-save no LocalStorage
        localStorage.setItem('ghost_note_content', text);
        localStorage.setItem('ghost_note_title', titulo);
        
        status.innerText = "Alterações salvas";
        setTimeout(() => { status.innerText = "Salvo localmente"; }, 2000);
    };

    // Carregar dados salvos ao abrir
    window.onload = () => {
        if(localStorage.getItem('ghost_note_content')) {
            editor.value = localStorage.getItem('ghost_note_content');
            tituloInput.value = localStorage.getItem('ghost_note_title');
            updateAll();
        }
    };

    editor.addEventListener('input', updateAll);
    tituloInput.addEventListener('input', updateAll);
</script>

</body>
</html>
