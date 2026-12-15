# RYZE · arquitetura

Escrito em 15/12/2026, lido do repositório no commit `732d6c9`.

## Por que este documento é curto e não tem diagrama

Aqui não há sistema: não há código que rode, nem usuário, nem dado que entre ou saia. O repositório
guarda a identidade visual da marca (um guia em HTML autocontido e os arquivos do logo) e as fontes
usadas para gerar PDF com a marca. Um diagrama de casos de uso, de processo ou de containers não
teria o que mostrar. A decisão também está registrada no Sinapse, onde a especificação de desenho
deste projeto está marcada como "sem sistema".

## O que tem e quem usa

```
identidade/
  Identidade completa.html            guia de marca: cores, tipografia, logo e uso; abre no navegador
  logo-montanha.svg                   logo
  logo-montanha-preto.svg             logo monocromático preto
  logo-montanha-branco.svg            logo monocromático branco
  ryze-symbol-gold-transparent.svg    símbolo dourado, fundo transparente
documentos/
  fontes/                             TTF estáticos (um peso por arquivo) e a licença OFL
```

Quem consome são outros projetos: documentos e relatórios em HTML impressos em PDF pelo Chrome sem
interface leem as fontes de `documentos/fontes/`. A fonte estática existe porque o Chrome embute TTF
estático no PDF de forma previsível, o que a fonte variável não garante.

## Armadilhas

- O `.gitignore` ignora toda subpasta de `documentos/` exceto `fontes/`, além de áudio e vídeo.
  Documento de trabalho guardado em `documentos/<algo>/` fica só no disco, de propósito. Não
  versionar nada ali sem antes conferir o `.gitignore`.
- O repositório é **público**: nada de documento, nome ou dado de quem contrata entra aqui.
- O código (o guia em HTML) é MIT, as fontes são SIL OFL 1.1 e o nome, o logo e o símbolo são marca
  do autor, sem licença de reuso. Quem copia o guia não leva a marca junto.
