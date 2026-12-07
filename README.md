# Escola Sustentável

Jogo em que o jogador toma decisões para montar uma escola mais ecológica. As rodadas abordam água, energia, reciclagem, alimentação e outros temas ambientais.

Cada escolha soma pontos. Ao final, o jogo apresenta o resultado, dicas, conquistas e um ranking salvo no próprio navegador.

## Jogar localmente

Abra `Escola-Sustentável/Jogo-Meio-Ambiente.html` no navegador. Também é possível servir a pasta com Python:

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory Escola-Sustentável
```

Acesse `http://127.0.0.1:8000/Jogo-Meio-Ambiente.html`.

O projeto usa HTML, CSS e JavaScript, sem instalação de pacotes. A lógica das rodadas e da pontuação fica em `Escola-Sustentável/script.js`.

O ranking é local: não é compartilhado entre dispositivos ou jogadores de outros navegadores.
