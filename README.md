
# Maison des Arômes — Protótipo WebGL (Three.js)

Este é um protótipo **jogável em navegador** (desktop e mobile) que implementa:
- Mapa explorável com jardins (fileiras de plantas) e uma **estufa** com nota rara.
- **Sistema de tempo** com ciclo dia/noite (1 min real ≈ 6h in‑game).
- **Coleta de ingredientes** com janelas de horário que afetam a qualidade.
- **Missões** (Tutorial + 2 principais + Final).
- **Pirâmide olfativa** (inventário) com Top/Heart/Base.
- **Frasco** icônico (azul/roxo fav) como viewer no canto, “composto” na missão final.
- Partículas/vapor no laboratório (animação química).
- HUD minimalista “luxo/perfumaria” e “mãos” estilizadas no overlay.
- **Controles**: 
  - Desktop: WASD + mouse (Pointer Lock). `E` para interagir.
  - Mobile (iOS/Android): joystick virtual esquerdo para mover, arraste na tela para olhar, botão **Interagir**.

> Gráficos hiper‑realistas no nível *Unreal* exigem assets pesados e engine dedicada. Para entregar **agora**, usei Three.js com geometria/iluminação procedural (leve e portável).

## Como executar (sem instalar nada)
1) Baixe o arquivo ZIP abaixo e **extraia**.
2) Abra `index.html` no **Chrome** ou **Safari** do computador. No mobile, hospede a pasta (passo opcional abaixo) para carregar por HTTPS.

### Dica para mobile (iPhone/Android)
Para abrir no celular facilmente, hospede a pasta em:
- **GitHub Pages** (suba a pasta e habilite Pages) ou
- **Netlify**/**Vercel** (arraste a pasta e publique).  
Depois acesse a URL no iPhone/Android.

### Rodar com servidor local (opcional)
- **Mac**: `python3 -m http.server 8080` na pasta do projeto e abra `http://localhost:8080`.
- **Windows**: PowerShell `python -m http.server 8080`.
- **VS Code**: extensão *Live Server*.

## Metas & Conteúdo
**Ingredientes oficiais**: Vanilla, Rose Damascena, Cardamomo, Sândalo, Musk, Bergamota, Mandarina, Jasmim.  
**Missões**:
1. **Tutorial** — Colha 1× Bergamota (06:00–09:00).
2. **Missão 1** — Encontre a *Rose Damascena* rara na estufa.
3. **Missão 2** — Garanta: Top ≥1 (Bergamota/Mandarina); Coração ≥2 (Rose/Jasmim/Cardamomo); Base ≥2 (Sândalo/Vanilla/Musk).
4. **Final** — No laboratório, Interagir para compor o **frasco fav**.

## Limitações técnicas (realistas e honestas)
- Sem assets fotorealistas ou *path tracing* para manter leveza e compatibilidade imediata em iPhone/Android.
- Sem *multiplayer* (solicitado “singleplayer”).

## Próximos upgrades (se você quiser evoluir)
- Importar plantas e cenários em GLB/PBR.
- Pós-processamento (Bloom, AO, DoF).
- Som ambiente (pássaros, água) e *haptics* no mobile.
- *Savegame* via LocalStorage.

Bom proveito e me diga como quer personalizar o visual e a história! ✨
