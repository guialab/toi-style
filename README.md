# TOI Style

Skill para o Claude Code: faz vídeos com personagens 2D dentro de cenários 3D, tudo por código. Vem com biblioteca de personagens, bichos e 159 objetos 3D, um curta de exemplo e um guia para criar o seu próprio estilo.

![Personagens e objetos 2D em um cenário 3D](skills/toi-style/assets/cenario-boliche.jpg)

## Instalar

**O jeito mais fácil:** cole isto no Claude Code:

```text
Instale a skill TOI Style: baixe https://github.com/guialab/toi-style e copie a pasta skills/toi-style para a minha pasta de skills do Claude Code (~/.claude/skills/toi-style). Depois rode o scripts/conferir.py dela e me diga o que falta no meu computador.
```

**Ou por comando**, no terminal, com o Claude Code instalado:

```bash
claude plugin marketplace add guialab/toi-style
claude plugin install toi-style@toi-style
```

Abra uma conversa nova e peça: "usa o TOI Style para fazer um curta de 20 segundos com um gato e um peixe".

## Você precisa de

Blender, Node.js, Python 3.10 ou mais novo, ffmpeg e, no Windows, o Git. São todos gratuitos, e a skill confere o que falta.

Testado no Windows 11 com Blender 5.2 e placa NVIDIA. Em Mac, Linux ou outra placa deve funcionar, mas ainda não foi testado.

## Sons

As gravações são CC0, de uso livre. Autores em `skills/toi-style/kit/biblioteca/som/LICENCAS.md`.

## Licença

MIT: pode usar, modificar e distribuir, inclusive em trabalhos comerciais, mantendo o aviso de autoria do arquivo `LICENSE`. As gravações de som seguem a licença CC0.
